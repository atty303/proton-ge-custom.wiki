# INFINITAS WinHTTP timeout patch

## Overview

In a failing INFINITAS run, Wine's WinHTTP stopped waiting for response headers after approximately 21 seconds without receiving a response byte and returned `ERROR_WINHTTP_TIMEOUT`. This patch replaces that private 21-second fallback with timeout state and effective behavior observed on Windows 11 build 26200.

The patch has been exercised on the target INFINITAS system, and basic operation was normal during that run. This result does not independently validate every timeout combination covered by the Wine tests.

This is not a simple change from a 21-second constant to 90 seconds. It distinguishes two states observed on Windows:

- `WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT` has never been set.
- The application explicitly set `WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT`.

The implementation consists of two patches:

1. [`0057a-winhttp-match-receive-response-timeout-option-state.patch`](https://github.com/atty303/proton-ge-custom/blob/bdd67cf7a7406328b65e23cabe27bba336a1f331/patches/ge-video-rework/0057a-winhttp-match-receive-response-timeout-option-state.patch)
2. [`0057b-winhttp-use-effective-response-header-timeout.patch`](https://github.com/atty303/proton-ge-custom/blob/bdd67cf7a7406328b65e23cabe27bba336a1f331/patches/ge-video-rework/0057b-winhttp-use-effective-response-header-timeout.patch)

They were introduced by [`bdd67cf7a7406328b65e23cabe27bba336a1f331`](https://github.com/atty303/proton-ge-custom/commit/bdd67cf7a7406328b65e23cabe27bba336a1f331) (`fix: reimplement WinHTTP response timeout handling`).

## Contract observed on Windows 11

### Defaults

| Option | Queried value |
| --- | ---: |
| `WINHTTP_OPTION_RECEIVE_TIMEOUT` | 30,000 ms |
| `WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT` | 90,000 ms |

The default response value of 90 seconds does not mean that response-header reads always use a 90-second timeout. When the response timeout has not been explicitly set, header reads use the normal receive timeout. With the default 30-second receive value and 90-second response query value, an unresponsive server timed out after approximately 32 seconds in the native observation.

### Setter normalization

When the response timeout is explicitly set, its stored value is never lower than the current receive timeout.

```text
set_response(requested):
    response = max_timeout(requested, receive)
    response_set = true
```

When the receive timeout changes and the response timeout has already been explicitly set, the response value is raised to the new receive timeout when necessary. Lowering the receive timeout does not lower an existing response timeout.

```text
set_receive(requested):
    receive = requested
    if response_set:
        response = max_timeout(response, receive)
```

`INFINITE` (`0xffffffff`) is a valid explicitly configured value, so it cannot also serve as the sentinel for an unset option. It is retained as a special `DWORD` value and is not passed through an ordinary signed comparison.

Representative query results are:

| Operation | Receive | Receive-response |
| --- | ---: | ---: |
| default | 30,000 | 90,000 |
| response = 0 | 30,000 | 30,000 |
| response = 1,000 | 30,000 | 30,000 |
| receive = 2,000 | 2,000 | 90,000 |
| receive = 2,000; response = 3,000 | 2,000 | 3,000 |
| receive = 4,000; response = 3,000 | 4,000 | 4,000 |
| response = 3,000; receive = 4,000 | 4,000 | 4,000 |
| receive = 120,000 | 120,000 | 120,000 |
| receive = 0 | 0 | 90,000 |
| receive = `INFINITE` | `INFINITE` | `INFINITE` |
| response = `INFINITE` | 30,000 | `INFINITE` |

The same rules apply to sessions and requests. A new request snapshots the session's receive value, response value, and explicit-set state. Later changes to the session do not propagate to an existing request.

### Waiting for response headers

The timeout used for response-header reads is selected as follows:

```text
header_receive_timeout(request):
    if response_set:
        return normalized_response_timeout
    return receive_timeout
```

The default 30-second receive value and 90-second response query value therefore produce a 30-second header-read timeout. If receive is 2 seconds and response is explicitly set to 5 seconds, header reads use 5 seconds.

This is not an absolute deadline measured from the start of the request until all headers have arrived. It is an inactivity timeout applied to each socket read inside `read_reply()`. A response can therefore succeed after more than the configured timeout in total if header data continues to arrive at intervals shorter than that timeout.

Microsoft Learn describes the receive-response timeout as the timeout for receiving all response headers. Treating that description as an absolute deadline did not match the native behavior observed here. See [`WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT`](https://learn.microsoft.com/en-us/windows/win32/winhttp/option-flags#winhttp_option_receive_response_timeout).

## Wine implementation

### Patch 1: option state

The `session` and `request` objects store:

```c
DWORD receive_response_timeout;
BOOL receive_response_timeout_set;
```

A shared helper in `session.c` handles both session and request paths and centralizes:

- the unset query value, `max_timeout(90000, receive_timeout)`;
- clamping an explicitly set response timeout;
- raising an explicitly set response value when the receive timeout increases;
- preserving `INFINITE`;
- snapshotting the state when a request is created; and
- receive-timeout changes made through `WinHttpSetTimeouts()`.

### Patch 2: effective header timeout

The private 21-second `ACTUAL_DEFAULT_RECEIVE_RESPONSE_TIMEOUT` fallback in `request.c` is removed and replaced by `request_header_receive_timeout()`, which uses the explicit-set state.

The selector is applied to all relevant response-header paths:

- reading a response inside `WinHttpSendRequest()` when no request body is sent;
- reading a response through `WinHttpReceiveResponse()`; and
- reading an HTTPS proxy CONNECT reply.

Normal receive timeouts used when creating or reusing a keep-alive connection remain based on `receive_timeout`, not on the response option. After response headers have been received, the connection returns to the normal receive timeout as before.

The patch also makes `read_reply()` propagate `ERROR_WINHTTP_TIMEOUT` from a header read to its caller. Without this propagation, a socket timeout would not reliably reach the upper WinHTTP API.

## Wine tests

The changes add coverage to `dlls/winhttp/tests/winhttp.c`.

### Option state

The option tests cover:

- default values;
- the setter matrix on both sessions and requests;
- different setter orders;
- `0`, values below receive, 120 seconds, and `INFINITE`;
- snapshot inheritance when a request is created; and
- the absence of propagation when a session changes after request creation.

Older Windows versions may return `~0u` for the default response query. The native test accepts that existing behavior with `broken()` rather than adding an OS-version branch to the product code.

### Loopback header scheduling

The loopback tests assert client/server event ordering and results rather than exact elapsed time:

- implicit response timeout: receive 1 second, server delay 5 seconds -> `ERROR_WINHTTP_TIMEOUT`;
- explicit short timeout: receive 0.5 seconds, response 1 second, server delay 5 seconds -> timeout;
- partial-header stall: pause longer than the response timeout in the middle of the headers -> timeout;
- explicit long timeout: response 8 seconds, server delay 5 seconds -> success; and
- progressive headers: five bytes at 0.6-second intervals with a 1-second response timeout -> success even though the total duration exceeds 1 second.

These Wine tests were added as the regression contract, but their runtime execution was not part of the INFINITAS system check described above.

## Runtime validation

The patched runtime was used on the target INFINITAS system, where basic operation was normal. No application-specific exception or process-name condition was required.

The real-system run should not be interpreted as a precise timing conformance test. In particular, it did not isolate every setter combination or a controlled schedule in which the first response byte arrives only after 21 seconds.

## Non-goals

- Replacing the 21-second fallback with a fixed 90-second workaround.
- Reproducing Windows timer granularity or its approximately 0.5-2 second timing margin exactly.
- Refactoring all WinHTTP timeout handling.
- Extending the change to WinINet or another HTTP stack.
- Branching product behavior on the Windows build number.
- Adding an INFINITAS process-name check or another application-specific exception.
- Adding an absolute response deadline measured from the request start time.
