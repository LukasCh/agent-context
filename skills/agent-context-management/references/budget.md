# Will the next action fit?

Consider the next meaningful unit of work, not the percentage on a gauge. A short targeted test and a repository-wide trace have different requirements at the same occupancy.

1. Identify the running client, version, provider, model or alias, active configuration and any smaller request cap. Check what the meter includes. The model's advertised maximum is not necessarily the usable window.
2. Count the instructions, tool schemas, history and attachments already present **once**. Allow for the incoming tool result, reasoning, reply and client reserve. If some components are unknown, use a range rather than fake precision.
3. If comfortable, finish a tightly coupled action. At a verified phase boundary update the handoff even if there is no need to compact. If space is tight, request only the relevant lines, test failures or changed paths. Preserve authorized access to the full output.
4. If the task still will not fit, protect the [checkpoint](checkpoint.md) before considering a supported summary or a fresh session. Respect the user's choice and the client's recovery facilities.

## What does the client actually do?

| Observation | Evidence to inspect | Decision |
|---|---|---|
| A summary starts earlier than expected | Configured vs effective window, reserve, background start vs blocking pause | Compare the same event, not two percentages with different denominators. |
| A summary fails remotely | Provider route, supported operation, response status and availability of prior history | Keep the prior state. Do not send history to another provider as a workaround. |
| History shrinks then immediately refills | First post-summary request: repeated instructions, tool definitions, attachments and replayed outputs | Narrow the recurring payload before summarizing again. |
| Summary finishes but the same task stalls | Actual time left, stop reason, pending tools, repeated calls and elapsed summary time | Distinguish a deadline or tool fault from lost context. Stop a no-progress loop. |

Client-specific thresholds and recovery behavior change by release. Check the installed version and its documentation before giving commands. A practitioner's preferred working range is not a product trigger or a measured optimum. Background work can reduce visible delay without eliminating cost.
