# Print preflight: an A2A 1.0 project on AgentCore

Status: proposed · Scope: this repo, plus small changes in `ironbear-agentcore` (phase 1) and `Filacrypt` (phase 3)

## 1. Summary

You ask "can I print this 240 g bracket in black PETG?" and get back a print plan: which spool, which slot, what
temperatures, and whether it needs drying. If there is a real choice to make, you are asked before the plan is written.

The answer comes from separate agents that talk to each other over the A2A protocol (version 1.0):

| Agent | Job | Speaks A2A as |
|---|---|---|
| `printdesk` | Takes the request, asks the specialists, asks you when needed, writes the plan | Server and client |
| `filament` | Picks a spool and explains why. Knows filament and nothing else | Server |
| `printer` (phase 3) | Picks a printer and slot from what is loaded where | Server |

### Goals

- Learn A2A 1.0 by using all of its main parts: agent cards, messages, tasks, `INPUT_REQUIRED`, artifacts, streaming.
- End with something useful: a preflight check inside Filacrypt's chat.
- Follow the `ironbear-agentcore` and `AgentCore-NanoBanana` repos for layout, IAM, pipeline and docs.

### Not in this version

- Starting, stopping or monitoring prints. Filacrypt knows what is loaded, not whether a printer is busy.
- Slicing files or estimating grams from an STL. You give the weight.
- Changing anything in Filacrypt. The agents only read.
- Push notifications (A2A webhooks). Nothing here runs long enough to need them.

### Is A2A the right tool?

With one owner and a few small agents, plain MCP tools could do most of this. A2A earns its place when agents are built
and changed separately, keep their own reasoning private, and hold a conversation rather than answer one call. The
project is built that way on purpose, to learn it. The parts that would be the same either way (weight checks, spool
lookup) stay in plain code.

## 2. How it works

```mermaid
sequenceDiagram
    actor You
    participant C as Client (CLI, later Filacrypt chat)
    participant P as printdesk
    participant F as filament
    You->>C: 240 g bracket, black PETG
    C->>P: SendMessage
    P->>F: GetAgentCard (first call only)
    P->>F: SendMessage
    F-->>P: Task, INPUT_REQUIRED: two match, one has 180 g
    P-->>C: Task, INPUT_REQUIRED: same question
    C-->>You: Which spool?
    You->>C: The full one
    C->>P: SendMessage (same taskId)
    P->>F: SendMessage (filament's own taskId)
    F-->>P: Task COMPLETED + spool-choice artifact
    P-->>C: Task COMPLETED + print-plan artifact
```

- **Who calls whom.** The client starts it. After that `printdesk` calls `filament` directly on AgentCore Runtime, with
  no gateway between them.
- **How `printdesk` knows `filament` exists.** Its runtime ARN is an environment variable set at deploy time.
- **How it knows when to ask.** It reads `filament`'s agent card and turns each skill into a tool for its model. The
  model decides when to use it, so the skill's description matters.
- **Each hop has its own task.** You hold a `printdesk` task, `printdesk` holds a `filament` task, and `printdesk` keeps
  track of which belongs to which. The model never sees or handles task IDs.
- **The rule that is not left to the model.** `printdesk` can't complete a task without a `spool-choice` artifact from
  `filament`. Code checks this, not only the prompt.

## 3. Protocol decisions

| Decision | Choice | Why |
|---|---|---|
| Version | 1.0 only on our cards. The SDK's server also answers 0.3 calls | 1.0 is the point of the project |
| Library | `a2a-sdk` 1.x through `bedrock-agentcore[a2a-v1]` (`build_a2a_app`) | AWS's own wrapper: port 9000, health check and session headers are done |
| Not used | Strands' A2A add-on | Still pinned to `a2a-sdk` 0.3 |
| Binding | JSON-RPC over HTTPS | What the AWS wrapper serves |
| Agent to agent | Blocking `SendMessage` | One response with the whole task. On a resumed stream, updates arrive without the task first |
| Client to `printdesk` | Blocking in phase 1, streaming in phase 2 | Progress is for people |
| Results | Artifacts with a data part, not text | The receiver can check them against a schema |

### The version header

AgentCore Runtime does not pass `A2A-Version` to the container unless it is on the runtime's header allowlist. Without
it, the SDK assumes 0.3 and rejects 1.0 calls with error `-32009`. Every runtime here therefore sets:

```yaml
RequestHeaderConfiguration:
  RequestHeaderAllowlist:
    - A2A-Version
    - A2A-Extensions
```

The header is not on AWS's list of restricted headers, so it can be allowlisted. AWS's own A2A guide still shows 0.3
throughout (`a2a-sdk` 0.3, `message/send`), so don't copy its examples.

### Sessions

AgentCore sends all calls with the same session ID to the same container. The caller creates a UUID for a conversation
and uses it as both the A2A `contextId` and the `X-Amzn-Bedrock-AgentCore-Runtime-Session-Id` header (33 characters or
more, which a UUID is). `printdesk` does the same with a second UUID for `filament`. In phase 1 this is what lets a
follow-up find its task in memory. From phase 2 it only saves a cold start.

### Errors from the platform

Two behaviors that A2A clients don't handle on their own, so the shared client in `common/` does:

- **409 while a session starts or stops.** AWS says to retry after a short, growing delay.
- **Real HTTP status codes.** Runtime returns errors such as 404, 409 and 429 with the JSON-RPC error in the body, where
  A2A normally answers 200. The client reads the body before giving up.

### What the agents exchange

`filament` returns a `spool-choice` artifact and `printdesk` a `print-plan`. Field names follow Filacrypt's spool type.

```json
{ "spoolId": "7f3a...", "brand": "Prusament", "materialType": "PETG", "colorHex": "#1A1A1A",
  "remainingWeightG": 900, "neededWeightG": 240, "marginG": 660,
  "minNozzleTempC": 240, "maxNozzleTempC": 260, "minBedTempC": 70, "maxBedTempC": 90,
  "dryingTempC": 55, "dryingTimeMin": 360, "warnings": [] }
```

```json
{ "verdict": "ready", "spool": { "...": "the spool-choice" }, "printer": null, "slot": null,
  "steps": ["Load the spool", "..."], "warnings": [] }
```

`verdict` is `ready`, `ready_with_warnings` or `blocked`. Both schemas live in `containers/common/`, and each side
validates what it sends and what it receives.

## 4. The agents

### Models

| Agent | Model | Bedrock ID (template parameter) |
|---|---|---|
| `printdesk`, `filament`, `printer` | Claude Haiku 5.5 | `us.anthropic.claude-haiku-5-5` |

Each agent has its own model parameter, so one can change without the others. If `printdesk` turns out to need a stronger
model, the next step up is Claude Sonnet 5.6 (`us.anthropic.claude-sonnet-5-6`).

Calls go through the `bedrock-runtime` endpoint with the Anthropic SDK (`AnthropicBedrock`), the endpoint Filacrypt
already uses. AWS lists both IDs for `us-east-1`. If the account can't use Haiku 5.5, the fallback is Haiku 4.5, which
Filacrypt runs today. It needs different thinking settings, so that is a small code change and not only a new ID.

Each agent runs its own tool loop instead of an SDK helper, because the loop has to pause when a question goes back to
the caller.

### Tools

| Agent | Tool | What it does |
|---|---|---|
| `printdesk` | `ask_filament(message)` | Built from the card. Sends the A2A call, continuing the open task if there is one |
| | `ask_user(question)` | Ends the turn with `INPUT_REQUIRED` |
| | `submit_plan(...)` | Validates the plan, attaches the artifact and completes the task |
| `filament` | `find_spools(material, color, min_grams)` | Plain code over the spool list |
| | `check_weight(spool_id, needed_grams)` | Plain code: remaining, margin, enough or not |
| | `ask_caller(question)` | Ends the turn with `INPUT_REQUIRED` |
| | `submit_choice(spool_id, reason)` | Builds the artifact from the spool's record, so the model can't misquote a number |

**The arithmetic is never the model's.** A print needs its weight plus a margin of 5% or 10 g, whichever is more.

**When the model misbehaves.** The loop stops after 8 model calls and fails the task with a clear message. A refusal or
an invalid tool call does the same. `printdesk` treats a failed `filament` task as `blocked` and says why.

### Where spools come from

| Phase | Source |
|---|---|
| 1 and 2 | `sample-spools.json`, about 12 made-up spools chosen to cause questions: one too light, two alike, one that needs drying, one empty |
| 3 | Filacrypt sends the workspace's spools and printers as a data part. Code passes them on; the model doesn't copy them |

**How Filacrypt sends them.** Its chat function already verifies the user, checks that they may see the workspace's
filament, and reads spools from Filacrypt's own table for its other tools. The new `check_print` tool does the same read
in code, then puts the result in the A2A message next to the question:

```json
{ "messageId": "...", "contextId": "...", "role": "ROLE_USER",
  "parts": [
    { "text": "Can I print a 240 g bracket in black PETG?" },
    { "data": { "spools": [ { "spoolId": "7f3a...", "materialType": "PETG", "colorHex": "#1A1A1A",
                              "remainingWeightG": 900, "status": "stored" } ] } } ] }
```

- `printdesk` passes the data part on to `filament` in code. Neither model has to repeat it, and `filament`'s
  `find_spools` tool searches it.
- Only the fields a preflight needs are sent. Prices, purchase details and notes stay in Filacrypt.
- Spools are sent once, with the first message, and kept with the task. A follow-up sends only the answer.
- The agents never hold a key to Filacrypt, and can only see what that user was allowed to see.

The alternative is for `filament` to call Filacrypt's API itself with a connection key. Those keys deliberately can't read
spools today, so it would need a new permission in Filacrypt, a stored key for each workspace, and a way to know which
workspace is being asked about. It becomes the better choice if other apps start calling the agents.

## 5. Repository layout

```
agentcore/
  template.yaml              # root stack: SAM transform + nested stacks only
  samconfig.toml.example
  infrastructure/
    roles.yaml               # RolesStack     - one execution role per agent
    tasks.yaml               # TasksStack     - DynamoDB table (phase 2)
    filament.yaml            # FilamentStack  - runtime + resource policies letting printdesk in
    printdesk.yaml           # PrintdeskStack - runtime, given filament's ARN
    monitoring.yaml          # MonitoringStack - dashboard + alarms (phase 2)
  containers/
    common/                  # schemas, signed A2A client, model loop, event log, task store
    printdesk/               # Dockerfile, app/, tests/, requirements*.txt
    filament/                # the same, plus sample-spools.json
client/                      # command-line A2A client (Python)
codepipeline/                # pipeline template, buildspecs, scripts, iam/
docs/plan.md
```

- **Roles come first in their own stack.** `filament`'s resource policy names `printdesk`'s role, and `printdesk` needs
  `filament`'s ARN. With the roles created first, neither stack waits on the other in a circle.
- **Two images, not one with a switch.** Each agent can be rebuilt or replaced alone, which is the promise of A2A. Both
  are built from `agentcore/containers/` so they can copy `common/`.
- **Python**, like NanoBanana.

### Names

| Thing | Name |
|---|---|
| App stack / pipeline stack | `agentcore-a2a` / `agentcore-a2a-pipeline` |
| Runtimes | `a2a_prd_printdesk`, `a2a_prd_filament` |
| Execution roles | `a2a-prd-printdesk-runtime-role`, `a2a-prd-filament-runtime-role` |
| ECR repositories | `ironbear-agentcore/printdesk`, `ironbear-agentcore/filament` |
| Hand-made IAM | `ironbear-agentcore-a2a-*` |

## 6. Permissions

| Role | May do |
|---|---|
| `filament` runtime | Call its own model, pull its own image, write logs, traces and metrics |
| `printdesk` runtime | The same with its own model, plus `InvokeAgentRuntime` and `GetAgentCard` on `filament` only |
| You, on the command line | `InvokeAgentRuntime` and `GetAgentCard` on `printdesk` only (`caller-policy.json`, attached by hand) |

- **`filament` also has to let `printdesk` in**: a resource policy on the runtime and one on its `DEFAULT` endpoint, as
  NanoBanana does for the gateway.
- **Calls are signed with SigV4** (service `bedrock-agentcore`) by a small signer in `common/`, for the card and for
  messages. The command-line client uses the same code.
- **Model access** needs two resources per model: the inference profile, and the foundation model in any region.
- **Boundaries.** One permissions boundary per runtime role, created by hand like NanoBanana's.
- **Who the user is.** IAM proves which program is calling, not which person. That is enough while the spools are made up.
  In phase 3 Filacrypt checks membership before it sends anything, and passes on who the user is.

## 7. Phases

Each phase ends with something that runs.

### Phase 0: checks before building

| Check | How | If it fails |
|---|---|---|
| Your account may use Haiku 5.5 | One `bedrock-runtime` call with the AWS CLI | Request access, or fall back as in section 4 |
| `docker build` for arm64 works where you build by hand | NanoBanana's Dockerfile | Use the pipeline only |

### Phase 1: two agents that talk

| # | Story | Done when |
|---|---|---|
| 1.1 | Shared code: schemas, signed A2A client, model loop, event log | Unit tests pass with a fake model |
| 1.2 | `filament` with sample spools | Its card is served, and each kind of sample request gets the right answer or question |
| 1.3 | `printdesk` | With both running locally, the flow in section 2 works, including the resumed task |
| 1.4 | Command-line client: `card`, `ask`, `reply`, and `--raw` to print every message | It works against local and deployed agents |
| 1.5 | `printdesk` and `filament` in `AppRepositories` (`ironbear-agentcore`) | Both ECR exports exist |
| 1.6 | Roles, runtimes, resource policies, IAM files | `cfn-lint` passes and the stack deploys by hand |
| 1.7 | Prove A2A 1.0 on AWS | A 1.0 call reaches both agents, a follow-up finds its task, and a direct call to `filament` with your own credentials is refused |

1.7 is the riskiest story, so deploy a `filament` that only echoes as soon as 1.6 allows, before the prompts are polished.
For the refusal test, use an identity with only the caller policy: an admin's own permissions may be enough to get in.

### Phase 2: make it dependable

| # | Story | Done when |
|---|---|---|
| 2.1 | Pipeline: verify, approve, build both images, deploy | A push to `main` deploys |
| 2.2 | Tasks and conversations in DynamoDB, kept for 1 day | A question can be answered after the session has ended |
| 2.3 | Streaming to the client: "asking filament...", then the plan | The command line shows progress |
| 2.4 | One JSON log line per A2A call and per model call; dashboard, alarms | You can see calls, failures, time and tokens per agent |
| 2.5 | A set of about 20 requests with expected outcomes | It runs with one command and reports a score |

`a2a-sdk` has stores for memory and SQL only, so 2.2 writes a small DynamoDB `TaskStore` (save, get, list, delete). Use
2.5 to decide whether Haiku is good enough for `printdesk`.

### Phase 3: real spools, in Filacrypt

| # | Story | Done when |
|---|---|---|
| 3.1 | Agents accept spools and printers as a data part | Sample data is used only when none is sent |
| 3.2 | `printer` agent | The plan names a printer and slot, and says when a spool has to be moved |
| 3.3 | A `check_print` tool in Filacrypt's chat, calling `printdesk` over A2A | It answers in the app with real spools |
| 3.4 | Follow-up questions in the chat | Answering in the chat continues the same task |
| 3.5 | Tasks belong to a user | One user can't read or continue another's task |

Filacrypt's chat function calls `printdesk` directly with its own IAM role; it doesn't need a gateway. The chat keeps no
state on the server, so 3.4 has to carry the open task's ID with the conversation. That
function times out after 60 seconds, so measure a whole preflight at the end of phase 2.

### Phase 4 (optional): A2A through a gateway

Nothing else needs this. It is worth doing to learn A2A through a gateway, or if people without AWS credentials should
call `printdesk` from outside Filacrypt. For sign-in alone, Runtime can check Cognito tokens itself.

Runtime targets can't be added to a gateway of the MCP protocol type, so this is a **second gateway**, in
`ironbear-agentcore` beside the first and using the same user pool. It forwards A2A messages unchanged at
`/<target>/invocations`, and supports streaming.

| # | Story | Done when |
|---|---|---|
| 4.1 | Try it by hand: gateway, Runtime target, 1.0 call | We know whether the version header, the card and streaming get through |
| 4.2 | The gateway, its role and logs as a nested stack, with exports | It deploys with the existing pipeline |
| 4.3 | `printdesk` as its target | A signed-in user can run a preflight; anyone else is refused |
| 4.4 | Sign-in for the command-line client | `login` opens the existing sign-in page |

Known questions for 4.1: the card advertises the runtime's own address, so a client that follows it would go around the
gateway; AWS documents only `POST` for a Runtime target, so the card may not be readable through it; the target has its
own list of headers to pass on (10 at most); and `printdesk` needs a trusted way to learn who the user is.

### Later, if wanted

- **Claude:** one MCP tool on the existing gateway that passes requests to `printdesk`.
- **Registry:** list the agents in AgentCore's Registry. It has an A2A record type, but no CloudFormation resource was
  found, so it needs a script.
- **Signed agent cards**, a 1.0 feature.
- **Swap `filament` for one built on another model or framework**, without touching `printdesk`. The best test of the idea.

## 8. Testing

| Level | What | Needs AWS |
|---|---|---|
| Unit | Spool search, weight margin, schemas, signing, 409 retry, task store | No |
| Protocol | Both agents in one process with a fake model: question, resume, unknown task, 0.3 call, missing header, failed specialist | No |
| Image | The container starts, serves its card and answers a 1.0 call. Runs in the pipeline before the push | No |
| Deployed | Story 1.7 as a script, run by hand after a deploy | Yes |
| Quality | The request set from 2.5, with real models | Bedrock only |

## 9. Risks

| Risk | Confidence | Answer |
|---|---|---|
| 1.0 fails somewhere on Runtime | Low risk. One user reports testing the header allowlist on a deployed runtime; AWS's docs neither mention the header nor show 1.0 | Prove it in 1.7 before anything else |
| The gateway doesn't carry 1.0 cleanly | Unknown | 4.1 decides. Nothing else depends on it |
| The account can't use Haiku 5.5 | Low risk. AWS lists it, but account access is separate | Phase 0, with a fallback |
| The model asks too much, or picks without asking | Likely at first | The request set in 2.5, and code checks on what it submits |
| `a2a-sdk` changes quickly (six minor or patch releases since October 2026) | High | Pin exact versions and upgrade on purpose |
| A preflight is too slow for the chat (60 second limit) | Unknown | Measure in phase 2. If it is, send the reply when it is ready |

## 10. What was checked, and how

| Claim | Basis |
|---|---|
| AWS's Python SDK serves 1.0 and also answers 0.3 | Ran it: `bedrock-agentcore` 1.30.0, `a2a-sdk` 1.4.1 |
| Question, relay and resume work across two agents | Ran a prototype of section 2 with two local servers and no models |
| A 1.0 call without the header is rejected | Ran it |
| Runtime drops the header unless it is allowlisted | [Issue 591](https://github.com/aws/bedrock-agentcore-starter-toolkit/issues/591), opened by an outside contributor who tested it on a deployed runtime. Not tried here |
| Runtime supports the `A2A` protocol on port 9000, and has a card operation | AWS SDK service model, and the CloudFormation schema for the protocol |
| CloudFormation supports the allowlist and Runtime targets on a gateway | CloudFormation schema |
| A gateway for Runtime targets can't use the MCP protocol type, and streams | [AWS docs](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-http-runtime.html) |
| 409 retries and HTTP status codes | [AWS docs](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-a2a-protocol-contract.html) |
| Sessions keep one container until 15 minutes idle or 8 hours, by default | [AWS docs](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-sessions.html) |
| Model IDs, endpoint and region | AWS model cards for [Sonnet 5.6](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-5-6.html) and [Haiku 5.5](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-5-5.html) |
| Anything on a deployed runtime | **Not tried yet** |

## 11. Decisions

Made:

1. **Haiku 5.5 for every agent**, with test requests in 2.5 to check that it is good enough.
2. **No gateway** unless phase 4 is wanted.

To confirm:

1. **Filacrypt sends the spools with the request**, instead of giving the agents a key (section 4). Needed by phase 3.
2. **Two images and two ECR repositories**, one per agent. Needed by phase 1.
