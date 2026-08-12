# Scheduled WeChat Web Automation — Prompt Template

> Replace every `{{...}}` placeholder with real information and remove sections that do not apply. Attach the target URL, relevant screenshots, and examples of the expected result. The task may involve reading information, sending a message, downloading a file, generating a report, updating a record, submitting a form, making a reservation, or another web operation. Keep secrets and personal data in local configuration files and never commit them to Git.

## Objective

Create a reliable Windows-based automation for the following WeChat web task. Implement the script, configure its schedule, and verify it without triggering unintended real-world actions.

- URL: `{{URL}}`
- Task name: `{{TASK_NAME}}`
- Action type: `{{read / search / send / download / generate / update / reserve / submit / other}}`
- Target: `{{exact page, contact, file, record, store, event, product, or other object}}`
- Required steps: `{{ordered list of navigation, selection, input, click, download, send, or save actions}}`
- Expected result: `{{page state, message, file, record, confirmation, or other observable output}}`
- Scheduled start time: `{{HH:mm:ss}}`
- Time zone: `{{Asia/Shanghai}}`
- Allowed execution window: `{{for example, 09:00:00–09:10:00; use "none" if unrestricted}}`
- Hard stop time: `{{HH:mm:ss}}`
- Recurrence: `{{daily / weekdays / selected weekdays / selected dates}}`
- Timing sensitivity: `{{must finish within one minute / anytime today / no special requirement}}`

## Inputs and Operation Parameters

Use the screenshots and the following values. Inputs may be form fields, search terms, message text, filenames, filters, target states, or other parameters. First inspect the page and screenshots to resolve missing details independently. Ask me only when a missing detail cannot be discovered and would materially change the result.

| Parameter | Value |
|---|---|
| Target identifier | `{{name, ID, or exact label}}` |
| Input or content | `{{text to enter, send, search for, or process}}` |
| Filters or selection rules | `{{date, status, category, or other criteria}}` |
| Output destination | `{{directory, filename, recipient, conversation, or target system}}` |
| Additional parameters | `{{key: value}}` |

Store personal information, message content, business data, and credentials in a local configuration file. Do not hard-code sensitive values in the main logic or commit them to version control. Restrict configuration, logs, screenshots, downloads, and diagnostics to the current Windows user. Never log complete phone numbers, cookies, tokens, credential-bearing query parameters, or other sensitive data.

## WeChat Web Compatibility

If the page says it can only be opened inside WeChat, determine how that restriction is implemented before choosing a solution. If it only checks the user agent or browser environment, use Playwright to emulate the iPhone WeChat embedded browser. Do not control or sign in to my real WeChat account, and do not request my WeChat password.

Pause and tell me exactly what I must do if any of these are required:

- WeChat OAuth approval or an existing authenticated WeChat session
- SMS, image, interactive, or human verification
- A business choice that cannot be determined from the page or screenshots
- Acceptance of new terms, payment, or another irreversible decision

Do not bypass CAPTCHAs, access controls, rate limits, or security mechanisms.

## Execution and Safety Policy

- Operate only on the specified target. Never substitute another contact, page, file, record, store, event, product, or option.
- If the task has a strict window, start `{{30–60 seconds recommended}}` early and prepare the environment. Otherwise, start at the scheduled time.
- Wait at least `{{3 seconds recommended}}` between retries. Use reasonable delays to avoid excessive traffic, rate limiting, account restrictions, or duplicate actions.
- Stop at the hard deadline. Do not poll indefinitely.
- When a temporary condition prevents execution, retry only within the allowed window.
- Stop immediately after the completion conditions are satisfied.
- Read-only actions such as navigation, searching, filtering, and inspection may be retried safely.
- Actions with side effects—such as sending, submitting, reserving, ordering, confirming, or updating—must be checked immediately before execution and performed at most once.
- After a side-effecting action is issued, treat its state as `possibly_executed` if the page times out, the browser crashes, result detection fails, or evidence capture fails. Do not retry it automatically.
- For downloads and generated files, avoid duplicate output and never overwrite an existing result unless explicitly allowed.
- If the site terms prohibit automation, do not perform actions that alter external state. Report the restriction to me.

## Completion Criteria and Evidence

Do not rely on a URL change alone. Define completion conditions appropriate to the task and verify them using multiple signals where possible:

- Explicit completion text or target state: `{{sent / updated / reservation confirmed / no pending data / other}}`
- Expected record values, fields, list counts, or page content
- A message appearing in the correct conversation or an auditable operation record
- A downloaded or generated file with the expected name, type, size, and content
- A business artifact such as a reservation code, QR code, redemption code, or order number
- A known result-page path or a verified read-only query result

After completion, wait for relevant content and files to finish rendering or downloading. Then:

1. Save only the evidence needed to verify the result, such as a screenshot, output file, summary, or operation record.
2. Name screenshots `YYYY-MM-DD-completed-{{TASK_SLUG}}.png`. Give other outputs clear, collision-safe names.
3. Send a Windows notification containing the final status and the local evidence or output location.
4. Do not upload sensitive data, business records, or credentials to an external service unless explicitly instructed.

If the result is ambiguous, save `YYYY-MM-DD-unknown-result.png` and diagnostic data, then notify me for manual review. Read-only checks may continue, but do not repeat an action that may have caused a side effect.

## Reliability and Diagnostics

For tasks with a strict time window, non-repeatable actions, or hard-to-reproduce failures, implement diagnostics without delaying the critical path:

- Before a critical action, recover from network failures, page errors, or browser crashes only within the allowed execution window.
- Capture unhandled exceptions and full stack traces.
- Save scheduler stdout, stderr, and the process exit code.
- Log each run start time, major phase, sanitized page URL, and final state.
- Record `console.error`, `pageerror`, HTTP 4xx/5xx responses, and failed request hostnames and paths.
- Save a failure screenshot and a Playwright trace containing screenshots, snapshots, and sources.
- Distinguish failures in advertising or analytics resources from failures in task-critical endpoints.
- Store logs and diagnostics by date and retain the latest `{{30}}` days. Do not delete result evidence that still needs to be retained without my authorization.
- Allow at most `{{2}}` process-level restarts. A restart must never repeat a possibly completed side-effecting action. Persist a local critical-phase marker when needed to prevent cross-process duplication.

## Windows Scheduling and Power Requirements

Use Windows Task Scheduler for the local script. Do not create a duplicate Codex scheduled automation.

- Start at `{{HH:mm}}` according to the recurrence rule.
- Run in the background while the screen is locked, without storing or entering the Windows password.
- Enable `WakeToRun` and wake timers for both AC and battery power in the active power plan.
- Allow the task to start on battery and continue if AC power is disconnected.
- Enable `StartWhenAvailable`. If the hard deadline has passed, exit without performing side-effecting actions. A read-only task may run late only when configuration explicitly allows it.
- Allow only one running instance.
- Set the execution limit slightly longer than the task window.

State the operating prerequisites clearly: the computer must be powered on, the Windows account must remain signed in, and the network must be available. The screen may be locked and the computer may be asleep, but it must not be shut down, signed out, fully hibernated, out of battery, or offline. After wake-up, keep the screen locked.

## Implementation and Verification

Install the required Node.js, Playwright, and browser components. Ask me only when a password, verification code, authorization, irreversible decision, or undiscoverable business choice is required.

Complete these non-destructive checks before enabling the production schedule:

1. Run syntax and static checks.
2. Unit-test completion detection, including negative cases that contain similar words in instructions or historical records.
3. Run the complete flow with `--dry-run`: perform safe navigation, reading, filtering, and input, but do not execute sending, submitting, updating, confirming, paying, or any other side-effecting final action.
4. Review screenshots or previews to verify the target, input values, operation sequence, and expected output.
5. Trigger the Windows task launcher manually and inspect its exit code, stdout, and stderr.
6. Create a temporary scheduled task and test the full sleep → timed wake → background execution → marker-file flow, then remove the temporary task.
7. Verify the production task state, next run time, wake settings, battery settings, single-instance policy, and restart policy.

Never perform a real send, submit, update, reservation, purchase, or irreversible action merely for testing. Reserve such actions for the production window. A purely read-only task may be tested end to end when it has no business impact.

## Final Delivery Report

Report the following concisely:

- Script and configuration locations
- Windows task name, state, and next run time
- Verification results and anything that could not be tested in advance
- Result evidence, output, log, and diagnostic locations
- Required computer state
- Known risks, including power loss, network failure, site outage, UI changes, CAPTCHA, permission changes, duplicate operations, data changes, and competition for limited resources

The goal is reliable execution within explicit boundaries with sufficient evidence. Do not promise that an external system will be available, data will arrive on time, or limited inventory will be obtained. Clearly separate software reliability from external uncertainty.

## Minimal Configuration Block

For a new task, this section normally contains the values that need to change:

```yaml
url: "{{URL}}"
task_name: "{{TASK_NAME}}"
action: "{{read/search/send/download/generate/update/reserve/submit/other}}"
target: "{{EXACT_TARGET}}"
steps:
  - "{{STEP_1}}"
  - "{{STEP_2}}"

schedule:
  timezone: "Asia/Shanghai"
  start_task_at: "{{HH:mm:ss}}"
  window_starts_at: "{{HH:mm:ss or none}}"
  stop_at: "{{HH:mm:ss}}"
  recurrence: "{{daily/weekdays/selected weekdays/selected dates}}"
  allow_late_read_only_run: false

retry:
  minimum_interval_seconds: 3
  max_process_restarts: 2

completion:
  expected_text: ["{{COMPLETION_TEXT_1}}", "{{COMPLETION_TEXT_2}}"]
  expected_state: "{{EXPECTED_STATE}}"
  expected_output: "{{message/file/record/code/none}}"

inputs:
  content: "{{TEXT_OR_DATA_TO_ENTER_SEND_SEARCH_OR_PROCESS}}"
  filters: {}
  extra: {}

safety:
  has_side_effects: "{{true/false}}"
  allow_final_action_in_dry_run: false
  retry_final_action_after_unknown_result: false
```

