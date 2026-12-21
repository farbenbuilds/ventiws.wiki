# Close and errors

A socket's state, an error object and a close event describe different parts of the same incident. Keep all three when diagnosing a failure.

## Read the state first

| State | Value | What to do |
| --- | ---: | --- |
| `CONNECTING` | 0 | Attach listeners and wait for `open`. Sending now can throw. |
| `OPEN` | 1 | Send application data subject to your queue policy. |
| `CLOSING` | 2 | Stop producers. A close exchange or transport shutdown is in progress. |
| `CLOSED` | 3 | Release application state. Create a new socket for a new attempt. |

Use the named constants when comparing `readyState`. Recheck the state after an asynchronous operation that might outlive the connection.

## Choose close or terminate

Use `close(code, reason)` to exchange close frames. The default closing timeout is 30 seconds. Call `terminate()` when immediate teardown is required, such as after an application deadline. A terminated connection may look abnormal to the peer.

Validate a close reason before initiating shutdown. A control frame can carry 125 bytes. The close status uses two, leaving **123 UTF-8 bytes** for a reason. Characters can occupy several bytes. A rejected close argument can leave the socket closing, so do not rely on retrying with a shorter reason.

## Interpret the observed code

| Code | Interpretation | Useful next question |
| --- | --- | --- |
| 1000 | Normal completion | Did the application finish its exchange? |
| 1001 | Endpoint going away | Was a server draining or a client leaving? |
| 1002 | Protocol error | Which frame or negotiation rule failed? |
| 1005 | No status supplied | Did the peer close without a status payload? |
| 1006 | Abnormal closure | Did TCP, TLS, a timeout or termination interrupt the exchange? |
| 1007 | Invalid payload data | Did the text decode as UTF-8? |
| 1008 | Policy violation | Were fragment or buffered-read limits reached? |
| 1009 | Message too large | Which route and decoded message limit applied? |

Codes 1005 and 1006 are observations. Never send them in a close frame. The implementation accepts application codes from 3000 through 4999. Agree on their meanings with your peer.

## Record the original cause

Attach `error` and `close` listeners separately. Save `error.code` before cleanup and decode the close reason for display. Compare stable codes in tests. A buffered-chunk failure can report `WS_ERR_TOO_MANY_BUFFERED_PARTS` with wording that mentions fragments.

[Close validation](https://github.com/farbenbuilds/ventiws/blob/main/src/protocol/close-codes.ts) · [Error-code matrix](https://github.com/farbenbuilds/ventiws/blob/main/docs/compliance-error-codes.md) · [Troubleshooting](https://github.com/farbenbuilds/ventiws/wiki/Troubleshooting)
