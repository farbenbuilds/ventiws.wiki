# Logging

ventiws includes a process-wide development logger. It starts enabled by default. The quickest way to interpret the output is to run the [loopback example](https://github.com/farbenbuilds/ventiws/wiki/Getting-Started) once with logging enabled and once with it disabled.

## Read an exchange

The server announces its version and local listening address. A loopback client produces two open records because both ends run in one process. The `connection` record describes the accepted side. The `client` record describes the initiating side. At the end, expect one close per side and a server close.

The clock is local wall time. Severity is represented by ANSI color. A lifecycle record can appear before your corresponding event handler runs, so it does not prove the handler succeeded. The library omits per-message, ping and pong records to avoid writing output for every frame.

## Control output

| Requirement | Action |
| --- | --- |
| Keep stdout clean from startup | Set `VENTIWS_LOG=0` in the process environment before importing ventiws. |
| Toggle logging at runtime | Use `setLoggerEnabled(false)` or `setLoggerEnabled(true)` from `ventiws/logging`. |
| Emit a manual development record | Use `info`, `warn` or `fatal` from the same subpath. The arguments describe the component and status. |
| Gather per-request telemetry | Attach application listeners and include your own identifiers, timing and outcome. |

Changing the environment after import does not change the already initialized flag. The runtime switch affects the whole process, including other servers. The `fatal` helper records a message and returns. The application decides whether to exit.

## Keep diagnostics useful

If you redirect stdout to a file, ANSI escapes may be present. Disable the logger when another program parses stdout. Record the server route, connection phase, error code and queue size separately where needed. Avoid storing cookies, access tokens or raw customer payloads in connection logs.

To investigate idle connections, instrument your own heartbeat deadlines. The absence of a ping line is expected even when frames are flowing.

[Logger details](https://github.com/farbenbuilds/ventiws/blob/main/docs/logging.md) · [Close and Errors](https://github.com/farbenbuilds/ventiws/wiki/Close-and-Errors)
