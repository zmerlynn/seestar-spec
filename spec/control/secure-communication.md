# Secure communication: session key envelope and encrypted Wi-Fi fields

This chapter specifies the secure-communication layer that firmware 9.75 adds to the JSON
control servers: the configuration switch that makes client verification conditional on the
64-bit build, the key envelope returned by a successful `verify_client`, the per-connection
crypto session derived from it, and the one use the imager makes of that session, the encrypted
Wi-Fi password strings. It extends [client verification](session-handshake/verification-and-roles.md#client-verification)
and touches the [network methods](network.md) and the `ap` section of
[`get_device_state`](device-state-and-settings.md).

## Conventions

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119 and RFC 8174 and bind
clients. Labels follow `CONVENTIONS.md`.

Everything in this chapter is new in firmware 9.75 (app 3.4.0 is the matching app release).
Firmware 9.31 has no key envelope, no crypto session and no encrypted fields, and the 9.31
statements in the session-handshake chapter stay as written for that firmware. READ claims are
for the 64-bit imager build of firmware 9.75 unless a section says otherwise; [Guider](#guider) and
[32-bit builds and guider parity](#32-bit-builds-and-guider-parity) give the guider and the 32-bit builds.

Basis: static analysis of firmware 9.75 (imager and guider, 64-bit and 32-bit builds), compared
with firmware 9.31. Claims are static unless marked OBSERVED; the few OBSERVED statements say
which device, firmware and date they come from. No private key, secret or per-session value is part of this
specification.

## What is and is not protected

R1. Firmware 9.75 does not encrypt the JSON-RPC stream (firmware 10.03 adds a whole-message record layer on port 4700; see [Whole-message encryption](#whole-message-encryption-rpc1-firmware-1003)). Framing, request and reply envelopes,
events and every method other than the four Wi-Fi methods in [Encrypted Wi-Fi strings](#encrypted-wi-fi-strings) stay plaintext, exactly as
in [the session chapter](session-handshake.md). There is no secure record layer and no
whole-stream decrypt failure state. READ.

R2. The crypto session protects selected string fields only. In the imager the only fields that
use it are the Wi-Fi passwords of `pi_get_ap`, `pi_set_ap`, `pi_station_set` and
`get_device_state` ([Encrypted Wi-Fi strings](#encrypted-wi-fi-strings)). READ.

R3. The ports that run client verification are unchanged: 4700, 4701, 4702, 4400 and 4040.
The image/file sockets, the updater and HTTP are outside this layer. READ.

## The configuration switch

R4. On the 64-bit builds of the imager and the guider, client verification is enforced when both
hold: the `secure_communication` switch is enabled and the connection's port is one of the
verification ports (R3). In firmware 9.31 only the port test existed, so verification was always
enforced on those ports. READ.

R5. The switch is a key in the device configuration file. The shipped 9.75 64-bit configuration
sets it to 1, and the built-in default is also enabled. The single character `0` disables it;
a missing key or any other value leaves it enabled. READ. A client cannot read or change it over
the control protocol as far as the inspected methods show. INFERRED.

R6. With the switch off, an external connection is served without verification: the silent
consumption of R30 in the [verification chapter](session-handshake/verification-and-roles.md#enforcement)
does not apply. READ. This is not a return to 9.31 Wi-Fi behaviour: the Wi-Fi handlers
independently need a crypto session (R22), and a connection that skips verification has none.
READ.

R7. `get_verify_str` and `verify_client` are intercepted by the fixed port set even when the
switch is off, so a client can still complete the handshake and obtain a session on a device
with the switch off. READ (interception); the consequence for a client that probes for a legacy
device (the app treats code 103 on `get_verify_str` as "no verification", R29 of the verification
chapter) is INFERRED: such a device answers the handshake instead of returning 103.

R8. Internal (loopback) connections count as verified for dispatch whatever the switch says, but
they have no crypto session unless they ran the handshake themselves (R12). READ. Requests
reaching the device through the remote tunnel arrive over loopback, so by this rule the Wi-Fi
password operations are not usable through the tunnel without a handshake on that stream.
INFERRED.

## Handshake changes and the key envelope

The wire exchange (`get_verify_str`, then `verify_client` with `sign` and `data`) keeps its
request shapes. Failure still returns 207, wrong parameter types still 105 and a missing id 200.
No new method name and no new event exists. READ.

R9. **Challenge.** The challenge is still a 32-character string returned as `result.str`. In 9.75
the device builds it from 24 random bytes encoded as base64; firmware 9.31 drew 32 characters
from a C-library pseudo-random generator. A client MUST treat it as opaque. READ.

R10. Firmware 9.75: **Session reset.** `get_verify_str` resets the socket: the verification state is
cleared, the stored challenge is replaced and any earlier crypto session is invalidated and
detached. A well-typed `verify_client` attempt also resets the verification state and the session
before it validates the signature, so a failed attempt leaves the socket unverified rather than
keeping an earlier verified state. A parameter-type rejection (105) happens before this reset and is
a different path. READ for the 64-bit imager and guider; the 32-bit builds contain the same
functions, but parity of every failure branch was not established. A client that re-authenticates on
an open connection MUST therefore expect to lose its session and MUST unwrap the new envelope. READ.

R11. **Success reply.** A successful `verify_client` replies with code 0 and a `result` object
that holds a single member `key_envelope`, replacing the numeric `result: 0` of firmware 9.31
([KeyEnvelope](../../catalog/control/schemas/KeyEnvelope.yaml),
[VerifyClientResult](../../catalog/control/schemas/VerifyClientResult.yaml)):

```json
{"jsonrpc":"2.0","Timestamp":"1234.123456789","method":"verify_client",
 "result":{"key_envelope":{"version":1,"wrap":"RSA-OAEP-SHA256","kdf":"HKDF-SHA256",
 "cipher":"AES-128-GCM","data":"<base64>"}},"code":0,"id":2}
```

A receiver MUST NOT require `result` to equal 0 and SHOULD accept a numeric 0 as success, because
the code retains an empty-envelope branch that returns the number 0 for alternate verification
paths. That branch is not the normal challenge handshake. READ.

OBSERVED (2026-10-17), firmware 9.75, official iOS app over a LAN proxy: a live `key_envelope`
carried exactly the five members `version`, `wrap`, `kdf`, `cipher`, `data`, in that order, and
nothing else, matching the shape above. The `verify_client` reply followed `get_verify_str`'s by
0.31 s; the app's next request (`get_device_state`) followed the `verify_client` reply by 62 ms.

R12. **Session creation is part of success.** The device attaches the session and marks the socket
verified only when the session was created. If creation fails, the reply is the ordinary
authentication failure 207. A client that never uses the envelope is not affected beyond losing
the Wi-Fi password operations; the device does not close the socket for ignoring it. READ
(creation required for success); INFERRED (no close).

R13. **Wrapping.** `key_envelope.data` is the base64 of an RSA-OAEP ciphertext of a freshly
generated 48-byte random secret. READ.

| Property | Value | Label |
|---|---|---|
| Key | An RSA public key of at least 1024 bits, fixed in the firmware | READ |
| Padding | OAEP | READ |
| OAEP digest and MGF1 digest | SHA-256 | READ |
| OAEP label | the ASCII string `seestar-rpc-envelope-v1:` followed directly by the 32-character challenge of this socket | READ |
| Plaintext | 48 random bytes | READ |

R14. A fixed public RSA key is embedded in the firmware; a client needs it for interoperability
and the device uses it for the wrapping. Where the key and its fingerprint are recorded is the
business of the embedded-constants chapter ([embedded constants](../auth/cloud-auth/embedded-constants.md));
this chapter does not reproduce it. Unwrapping the ciphertext needs the matching private key,
which is not part of the firmware and not part of this specification. A client without it can
verify but cannot read or write the protected fields. INFERRED.

R15. Because the label contains the challenge, an envelope is bound to one `get_verify_str` /
`verify_client` pair; a client MUST use the challenge it signed as the label when unwrapping.
READ.

R16. **Key derivation.** The 48-byte secret splits into a 16-byte salt (bytes 0 to 15) and 32 bytes of
input key material (bytes 16 to 47). HKDF with SHA-256 produces 20 bytes for each direction:
the first 16 bytes are an AES-128 key and the last 4 are the nonce prefix of that direction.
The HKDF info string is the ASCII text `seestar-rpc-v1/`, the first context string of the field
(for the Wi-Fi fields `wifi`), the character `/`, and the direction name: `s2c` for device to
client, `c2s` for client to device. READ. Both directions therefore have separate keys, and the
keys differ by field context. This corrects a shorter form (prefix plus direction only) that
omits the context string.

## Encrypted Wi-Fi strings

### Token format

R17. A protected string is the ASCII prefix `enc1:` followed by the base64 of a binary envelope.
The longer text `seestar-rpc-envelope-v1:` is the OAEP label prefix of R13, not the prefix of a
field string. READ.

```text
offset  length  content
0       16      session identifier (taken from the first 16 bytes of a buffer the session generates at creation)
16      8       sequence number, big-endian
24      4       nonce prefix (the 4 derived bytes of the direction)
28      8       sequence number again, big-endian (nonce suffix)
36      N       AES-128-GCM ciphertext
36+N    16      GCM tag
```

R18. The AES-GCM nonce is the 12 bytes at offsets 24 to 35 (prefix then sequence). READ. The
associated data is the concatenation of: the 16 ASCII bytes `seestar-field-v1` (exactly 16 bytes, no
terminating NUL); one direction byte (0 for data the device receives, 1 for data it sends); the 36
header bytes at offsets 0 to 35; and four context strings, each as a 2-byte big-endian length
followed by exactly that many bytes, with each string at most 256 bytes. READ (firmware 9.75 D64 and D32). The four Wi-Fi context strings have been read in both builds and appear in the following table in serialization order:

| Field | Context strings |
|---|---|
| `pi_get_ap` output | `wifi`, `pi_get_ap`, `passwd`, the AP SSID |
| `pi_set_ap` input | `wifi`, `pi_set_ap`, `key`, the SSID supplied in the same request |
| `pi_station_set` input | `wifi`, `pi_station_set`, `psk`, the SSID supplied in the same request |
| `get_device_state` output | `wifi`, `get_device_state`, `ap.passwd`, the AP SSID |

The string `wifi` is therefore a cipher context, not a JSON member (R22). Firmware 9.75 D64 and D32: `wifi` is a cipher-context label. For `pi_set_ap` and `pi_station_set`, the final context string comes from the parsed request SSID, collected as a C string and therefore ending at the first NUL. For `pi_get_ap` and the AP section of `get_device_state`, it is the AP reader's returned SSID string, copied by stored byte length after that build's status-text conversion. The context copies and AAD serialization add no trimming, case folding, normalization or terminating NUL. READ. The two builds' handling of malformed status escapes differs; this does not establish universal equality with raw radio SSID bytes.

R19. A field is bound to its method and field context by the context strings, so a ciphertext
from one field is not valid in another even on the same connection. READ.

R20. **Limits.** The device encodes plaintext of at most 128 bytes. A token it decodes must be
non-empty, at most 512 bytes, start with exactly `enc1:`, be valid base64 whose canonical
re-encoding equals the input, and decode to between 52 and 180 bytes. READ.

R21. **Sequence numbers and replay.** The device's outbound counter increments for each encoded
field; when it is exhausted the session is invalidated. Inbound, the sequence MUST be strictly
greater than the last accepted one for that session; the watermark advances only after the tag
verifies. A client MUST use a fresh increasing sequence for each protected string it sends and
MUST NOT resend an earlier token. READ. The session identifier MUST match that of the session.
READ.

### Methods and members

R22. The imager decodes or encodes Wi-Fi strings in exactly these places. The member names of
firmware 9.31 survive and hold the token in place of the plaintext; no `wifi` object is built or
read in these paths. READ (64-bit imager); the 32-bit handlers exist and their schema parity is
unverified:

| Method | Direction | Member | Notes |
|---|---|---|---|
| [`pi_get_ap`](../../docs/control/methods/pi_get_ap.md) | device to client | `result.passwd` (a flat `{ssid, passwd}` result) | A missing or inactive session is rejected with 570. |
| [`get_device_state`](../../docs/control/methods/get_device_state.md) | device to client | `ap.passwd` | The handler selects the `ap` section (when the selection list is empty or contains `ap`). With an active session it adds the encoded `passwd`; without one it still returns the section and omits `passwd`. A real encoding failure is returned as an error reply. |
| [`pi_set_ap`](../../docs/control/methods/pi_set_ap.md) | client to device | `params.key` | Decode failure returns the wrapper code 570 to 573 (R24). |
| [`pi_station_set`](../../docs/control/methods/pi_station_set.md) | client to device | `psk` in the object selected by `params.para` | Session activity is checked first, then the token is decoded. |

Neither "every state request needs a session" nor "selecting `ap` fails without one" is correct.
A client MUST NOT send these passwords in plaintext to a device that has a session: plaintext is
rejected as invalid encrypted data (R23). Plaintext values do not survive beside the tokens: the
members hold only tokens.

Client side. iOS app 3.4.0 has no encryption step for the station password: it sends `psk` in plaintext ([network R17g](network.md)). iOS app 3.4.1 adds one, used only while the app's encryption flag is set (see [device state](device-state-and-settings.md)), with the client-to-device context `wifi`, `pi_station_set`, `psk` and the SSID of the same request, as in the table above. If input validation, the session state or the encryption fails, the app does not send `pi_station_set` and reports a local error, code 2004, to the caller; the hidden-network screen displays its description, while the plain join path only logs it. This local code is not one of the device's reply codes. Both versions encrypt the `pi_set_ap` `key` under the same flag, and decode `get_device_state` `ap.passwd` with the device-to-client context `wifi`, `get_device_state`, `ap.passwd` and the AP SSID, passing an unprefixed password through unchanged. Neither version has a recovered `pi_get_ap` caller; dynamically built callers remain unresolved. READ (iOS app 3.4.0, iOS app 3.4.1); presentation through other entry points remains unresolved.


### Statuses and errors

R23. The decoder and encoder report one of five statuses, and the Wi-Fi wrapper maps them to
reply codes (listed in [errors](errors.md)). READ:

| Status | Meaning | Code | Error text |
|---:|---|---:|---|
| 0 | success | 0 | none |
| 1 | session inactive (a missing session also gives this) | 570 | `encrypted session required` |
| 2 | invalid encrypted data or context (includes plaintext) | 571 | `invalid encrypted data` |
| 3 | replayed or non-increasing sequence | 572 | `encrypted data replay rejected` |
| 4 | cryptographic operation failed | 573 | `cryptographic operation failed` |

An inactive session never passes plaintext through. A client MUST NOT assume that an absent or plaintext value is
accepted for compatibility with firmware 9.31; the decoder contradicts that.

R24. A wrapper failure is returned as the wrapper's own code, 570 to 573, as an ordinary error
reply: by `pi_get_ap` (570 for a missing or inactive session), by `pi_station_set`, by `pi_set_ap`
(decode failure; READ on both architectures) and by `get_device_state` (encoding failure only). Code
105 remains the separate wrong-type branch of `pi_set_ap`. A text-validation failure of the supplied
SSID or key (`pi_set_ap`) gives 102, READ in one inspection and not re-confirmed.

## Whole-message encryption (`rpc1`, firmware 10.03)

Firmware 10.03 (iOS app 3.5.0) adds a second protected form: a whole JSON message carried as one
`rpc1:` record. Basis: static analysis of the 10.03 imager (64-bit and 32-bit) and guider, and of
iOS app 3.5.0, compared with firmware 9.75 and app 3.4.1; independently reviewed. The static
findings were then partly confirmed on one S50 Pro running 10.03 (64-bit build) on 2026-12-01, with a
client that spoke `rpc1` itself over an external (non-loopback) connection to port 4700; those
results are marked OBSERVED below. The 9.75 field encryption above is unchanged
in format. No key, session value or secret is part of this specification.

R29. **Record format.** A protected message is the ASCII prefix `rpc1:` followed by the base64 of
the same binary envelope as R17 (session identifier, big-endian sequence, nonce prefix, sequence
again, AES-128-GCM ciphertext, 16-byte tag), terminated by the ordinary line delimiter. The
plaintext is the complete JSON message, with its own trailing CR/LF removed first. READ (10.03
imager both builds, app 3.5.0).

R30. **Keys and authenticated data.** The record uses the key envelope of R13 to R16, with the cipher
context `json` in place of `wifi`: the HKDF info strings are `seestar-rpc-v1/json/c2s` and
`seestar-rpc-v1/json/s2c`, so the keys differ from the Wi-Fi field keys. The associated data is built as in R18 (the same 16-byte
prefix, direction byte, 36 header bytes), followed by four context strings: `json` and three empty
strings. The nonce and the replay rule of R21 are the same. Field records and message records keep
separate sequence counters and separate receive watermarks on the device. READ.

R31. **Limits.** Plaintext is at most 2,097,152 bytes. A received record must decode to between 52 and
2,097,204 bytes, be canonical base64, and its decrypted text must not contain a NUL. The 32-bit
imager also enforces the plaintext limit on output; the 64-bit imager's output path has no explicit
test of it. READ.

R32. **Negotiation.** The app takes the mode from `result.key_envelope.msg_fmt` of the successful
`verify_client` reply (not from `result.msg_fmt`). Values: `none` (plain JSON), `enc1` (the R17 Wi-Fi
fields only), `rpc1` (whole messages). When the member is absent the app starts without encryption
and lets the legacy `can_encrypt` capability from `get_device_state` choose Wi-Fi field encryption.
Any other value makes the app refuse ordinary requests with a client-local error. The app sends
`get_verify_str`, `verify_client` and `test_connection` unprotected. READ (app 3.5.0). The guider
adds `msg_fmt:"rpc1"` to the successful envelope unless its `can_encrypt` configuration value is
`0`; the imager contains the member name but its reply construction was not traced. READ / unresolved.
OBSERVED (firmware 10.03, S50 Pro, 2026-12-01): the imager's successful `verify_client` reply on port
4700 carried `key_envelope` with the members `cipher`, `data`, `kdf`, `msg_fmt` (`"rpc1"`), `version`
and `wrap` (`"RSA-OAEP-SHA256"`); the envelope unwrapped and the session worked.

R33. **Device gate.** The device requires protection only when all of the following hold: the
connection's server port is 4700; the connection is verified; message encryption is enabled; and
the device is not in factory mode. The 64-bit imager additionally requires the `secure_communication`
switch (R4) to be enabled; the 32-bit imager has no such test. Ports 4701 and 4702, and the guider
ports 4400 and 4040, do not match this gate. READ (imager, both builds). The guider has the same
machinery with the port test selecting 4700, so it does not protect its own listeners. READ.

R34. **Plaintext still accepted on a gated connection.** Only objects whose `method` is one of
`get_verify_str`, `verify_client`, `pi_set_ap`, `pi_get_ap`, `pi_station_set` and `test_connection`
are accepted unprotected, alone or in a non-empty batch of such objects. A missing, non-string or
duplicated `method` is rejected. READ. OBSERVED (firmware 10.03, S50 Pro, 2026-12-01): on an armed
connection, a plaintext `test_connection` got a plaintext code-0 reply, while protected
`pi_get_time`, `test_connection` and `get_device_state` requests each got an `rpc1:` record reply with
code 0.

R35. **Failure.** A gated record that fails the decoder (any other plaintext request, bad base64,
bad tag, replay, size or NUL violation) makes the device close the connection before dispatch.
It does not send a 570 to 573 reply; those codes remain the Wi-Fi field statuses of R23. READ (64-bit
imager; every 32-bit branch was not independently reconstructed). OBSERVED (firmware 10.03, S50 Pro,
64-bit build, 2026-12-01): a plaintext `pi_get_time` on an armed connection made the device close
the connection at once, with no reply; it was a close, not a silent ignore.

R36. **Consequence for clients.** The gate of R33 reads stored device state only. The `msg_fmt` member the
device advertises is derived from the `can_encrypt` configuration value, is not a negotiation, and
does not lower the gate; a client's choice of mode, flag or parameter cannot lower it either. Both
shipped 10.03 packages set `can_encrypt` to 1 (and the 64-bit package sets `secure_communication` to
1), and no inspected method changes them. A client that completes verification on port 4700 without
unwrapping the key envelope can therefore send nothing beyond R34's list on that connection; the next
request of any other kind closes it. READ (static, imager both builds). Using `rpc1` requires the
private key of R14; the official app holds and uses that same private key, to unwrap its own
`verify_client` reply (embedded-constants.md: [Device-side client-authentication public key](../auth/cloud-auth/embedded-constants.md#device-side-client-authentication-public-key-location-only)). READ.

R36a. **Other listeners.** Port 4701 accepts single plaintext requests for the full local imager method
table after verification (including `get_device_state`, `iscope_start_view`, `get_setting` and
`set_setting`). It has no relay of unknown methods to the guider (`scope_goto` gets 103), does not
iterate arrays, and is not part of the ordinary `PiStatus` broadcast. Port 4702 exists only in the
auxiliary imager process and has the local table without the relay. The guider's port 4400 serves the
guider table in plaintext, including `scope_goto`; port 4040 serves only `set_settings` and
`disconnect`. All of this already holds in 9.75, and 10.03 does not extend R33 to these ports. READ.
OBSERVED (firmware 10.03, S50 Pro, 2026-12-01, listener table read on the device, no connection made
to these ports): ports 4700 and 4701 listen on all interfaces in the same main imager process; port
4702 listens on all interfaces in a second, separate imager process started with `-a` (the
auxiliary imager); ports 4400, 4030 and 4040 listen in the guider process, started with `-H`. All
three processes run as the unprivileged user `pi`. What 4701 and 4702 serve on a deployed device was
not exercised.

R37. **Related changes.** In 10.03 a `set_setting` request that contains `can_encrypt` is rejected
with 210 whatever its value (9.75 accepted `true`). READ (64-bit imager, reviewer-confirmed).
The app also accepts an incoming JSON array of objects and treats a message carrying `jsonrpc` or `id` as a reply; this is
client behaviour and says nothing about device batch support. READ (app 3.5.0).

### `rpc1` session mechanics

R38. **Session identifier.** The 16-byte session identifier at record offset 0 (R29) is the same
16 bytes as the HKDF salt (R16): both are the first 16 bytes of the single 48-byte material a
successful `verify_client` generates. There is no separate identifier value. READ (both imager
builds, app 3.5.0).

R39. **Direction coverage.** On a connection subject to R33's protection gate, arming does not
make every subsequent device-to-client line protected. A reply preserves its request's own
format: a reply to a request admitted in plaintext (R34, including the `verify_client` reply
itself) is plaintext; a reply to a protected request uses an `rpc1:` record. Device-initiated
output (broadcasts, guest-role notifications, ordinary `PiStatus` and `Alert`) uses automatic
per-recipient selection. When R33's gate applies and the recipient is armed and verified with a
session, this output takes the protected path unless its JSON passes R34's plaintext-method
classifier. Ordinary locally generated `PiStatus` and `Alert` broadcasts do not carry an
allowlisted `method` and take the protected path under those conditions. Raw event text forwarded
from the guider is not stripped of a `method` member before classification. READ (firmware 10.03,
both imager builds). Consequently, a forwarded line carrying `Event` and passing the
allowlisted-method classifier would qualify for plaintext output even on such an armed
connection. INFERRED; whether any shipped event producer emits that combination is unresolved. A
client MUST accept plaintext replies and qualifying plaintext forwarded-event lines interleaved
with protected records on the same armed connection. OBSERVED (firmware 10.03, S50 Pro,
2026-12-01): over about two minutes on an armed, idle connection (not imaging or guiding), the only
device-initiated line was a `PiStatus` event, and it arrived as an `rpc1:` record; no plain JSON
line arrived. Because no guider event occurred, the forwarded-event case above remains untested.

R40. **Batch frames.** A protected record's decrypted plaintext may be a JSON array of request
objects, handled by the device's existing batch dispatcher exactly as an unprotected array is: a
nonempty array's replies are collected into one protected record, sent as one `rpc1:` record, but
an empty array reaches the same dispatcher and produces no response at all, protected or
otherwise. The six-method allowlist of R34 does not apply inside such an array; it is a
restriction on unprotected input only. READ.

R41. **Sequence numbers.** Each session's four counters (field send/receive, message send/receive)
start at zero. The lowest value a receiver accepts is 1; a receiver otherwise only requires each
accepted sequence to be strictly greater than the last one accepted for that counter, not
consecutive, so a client MAY skip values. The app sends sequence 1 first. READ.

R42. **Authentication is one-directional.** The handshake authenticates the client to the device
(R9 to R16); it does not authenticate the device to the client. The app validates the envelope's
`version`, `wrap`, `kdf` and `cipher` members against fixed constants and requires the OAEP
decryption (labelled with its own signed challenge, R15) to succeed and yield exactly 48 bytes,
but none of that is a device identity proof: RSA-OAEP encryption under the embedded public key
does not establish who produced the ciphertext. READ for the checks; INFERRED for the conclusion.

R43. **Session lifetime and reconnection.** A session belongs to the TCP connection that completed
`verify_client`; accept allocates a fresh, unverified connection with no session, and close
invalidates it. Neither key derivation nor record authentication incorporates additional TCP
peer-address, port or socket-object data. An ordinary connection that
requires protected communication (R33) and reconnects after a dropped TCP connection MUST repeat
`get_verify_str` and `verify_client`; an old envelope or session cannot be reattached to the new
connection. READ for lifecycle; INFERRED for the reconnection requirement.

R44. **Concurrency.** The device does not hold one global session, nor an evidenced fixed cap on
verified sessions: new-connection admission counts distinct external peer IP addresses (limit 2,
or 8 in guest mode), not sessions, and rejects a new connection over that count with an `Alert`
(code 429) before closing it. Two connections from the same peer IP are not both counted against
that limit and can each hold an independent session. A new `verify_client` attempt on the
verification/session-reset path invalidates that connection's previous session before validating
the new verification data, whether or not the attempt subsequently succeeds. A successful
session-creating verification generates fresh random material; a failed re-verification can leave
the connection with neither its old session nor a new one. The challenge is cleared after session
creation is attempted and before its result is checked, so a session-creation failure also leaves
no reusable challenge. A master/guest role (R3's ports,
[verification and roles](session-handshake/verification-and-roles.md)) governs which methods a
connection may use; it is unrelated to session ownership. unresolved: a measured total session
capacity. READ.

## Guider

R25. On the 64-bit guider the switch, the predicate and the challenge and session lifecycle
mirror the imager (R4 to R15), including the default of enabled. The guider creates a crypto
session but nothing in it calls the field encoder or decoder, so no guider field is encrypted. READ.
The session's role there is client authentication on 4400 and 4040.

R25a. The 64-bit guider's serial-bridge control socket (the ser2net service) applies its client
authorisation check only while the switch is enabled. Firmware 9.31 did not gate that check on a
switch, and the 32-bit guider's version still does not. This is a firmware 9.75 difference of the
64-bit guider alone. READ.

## 32-bit builds and guider parity

R26. The 32-bit imager and guider have the crypto stack and create the key envelope on a
successful verification, but they have no `secure_communication` key and their predicate is the
port test alone. Verification is therefore always enforced on 4700, 4701, 4702, 4400 and 4040
(with the existing internal and factory exemptions), and there is no configured way to turn it
off. READ. The 32-bit imager encodes and decodes the Wi-Fi fields; the 32-bit guider does not.
READ. Parity of every malformed-input branch with the 64-bit build was not established.

R27. The challenge is 24 random bytes encoded as base64 (32 characters) on all four binaries
(imager and guider, 64-bit and 32-bit). The key envelope has the same fields on all four: version 1,
RSA-OAEP-SHA256 wrapping with the label of R13, HKDF-SHA256 and AES-128-GCM. The embedded
client-authentication key is a public key present in the 64-bit imager and in the 32-bit imager
and guider; no private key was found. READ.

R28. The decode statuses map to 570 to 573 identically in both imager builds; Wi-Fi password
encoding is used by `pi_get_ap` and `get_device_state`, and decoding by `pi_set_ap` and
`pi_station_set`. The guiders create sessions but encrypt no field. READ.

### Firmware 9.75 parity matrix: 32-bit imager and guider

Legend: READ means the disassembly was read; INFERRED a deduction; unresolved not traced. "D64" is
the 64-bit imager, "D32" the 32-bit imager, "G64" and "G32" the guiders. Firmware 9.75 throughout.

| Feature | 64-bit | 32-bit imager / guider | Verdict and label |
|---|---|---|---|
| Challenge (`get_verify_str`), 24 random bytes as base64 | yes | same in D32 and G32 | parity, READ |
| `verify_client` key envelope and crypto session | yes | same flow in D32 and G32 | parity, READ |
| Client authentication ports 4040, 4400, 4700, 4701, 4702 | port test and `secure_communication` flag | port test only; the layer is always on | differs, READ |
| `secure_communication` configuration key | honoured | does not exist in D32 or G32 | differs, READ |
| Serial-bridge client authorisation | G64 gated by the flag (new in 9.75) | G32 not gated | differs, READ |
| Wi-Fi password field encryption (`enc1:`) and 570 to 573 | D64 | D32 same behaviour; guiders encrypt nothing | parity, READ |
| Error-code table | full | identical except 545, 549 and 9000 to 9005, which are 64-bit only; D32 has 546 to 565, 570 to 573, 436 and 437 | subset, READ |
| `reset_setting` | 18 resettable descriptors, busy gating (259, 536) | D32 10 keys, no busy gating; transaction structure the same | partial parity, READ |
| `get_setting`/`set_setting` new keys | see [device-state-and-settings.md](device-state-and-settings.md) | `include_sensitive`, `sky_replay`, `can_encrypt`, `enable_dark_library` and `preview.raw_bin2` present with logic identical to D64 (traced to the address level); `comet_max_frame_num`, `motion_monitor`, `exp_ms.more_exposure` and `stack.startrail_mode`/`startrails_duration_min` confirmed absent (no matching string anywhere in the binary); the `annotation` string exists in the binary, but no setting branch for it (or its four sub-members) was found | parity for the traced keys, READ |
| Motion monitor, motion detection | yes | absent in D32 | 64-bit only, READ |
| Smart follow (`start_smart_follow`) | detection loop, error 254, motion-detection checks, stages `detecting`, `starting_track`, `tracking` | older worker with no 254 and no motion-detection checks, stage strings `waiting_target` and `starting_track`, log "wait for next target" | differs, READ (strings); semantics INFERRED |
| Sky replay getter and setter | force-disabled | identical in D32 | parity, READ |
| Temperature dark library | yes, with dark-library refresh during capture, `can_dark_correction` always true, and handling of a misplaced dark directory | library present; keeps the old dark-directory migration script; lacks the refresh during capture, the dark-correction check and the misplaced-directory handling; fit-failure log differs | older behaviour, READ (inventory); constants and `get_dark_files` shape not traced in D32 |
| `can_*` capability flags | the capability lookup recognises 7 models (S30, S50, S30P, S30Plus, S50P, S50N, S80), each with its own non-zero mask | the same flag names and bit order; the capability lookup recognises only 2 models (S30 and S50, exact board-name match), mask 0x14 (bits 2 and 4: `can_4k_quality`, `can_comet_post_stack`) for either; every other model string (S30P, S30Plus, S50P, S50N, S80) falls through to mask 0x00, losing all six flags | differs, READ: a real functional divergence, not just a documentation gap |
| Version greeting (`main_version`, `modules` from the local manifest) | yes | same shape in D32 and G32 | parity, READ |
| `clear_view_plan` failure code 218 | yes, and the power LED view-plan indicator is cleared | code 218 set; the LED call is absent; the file removal is INFERRED | partial parity, READ/INFERRED |
| Relay-to-slave check (conflict 203 and 524) | five-argument signature | four-argument signature; conditions not traced | partial, READ (signature) |
| Image send rate limiter | yes | same class and methods; the 32-bit build uses 32-bit sizes; bucket arithmetic not traced | present, READ (inventory) |
| Updater `ota_*` methods | six methods | same six in the 32-bit updater; no selective temporary-file cleanup | same set, READ; handler bodies and pending-receive timeout not traced |
| Network script Wi-Fi state check (`COMPLETED`) | yes | same | parity, READ |
| Source-id busy gate (65 s) | yes | present; constant unverified (INFERRED) | partial, INFERRED |
| Peer-to-peer rate limit and licence-key change | the rate setter clamps to [65536, 67108864] B/s, bucket capacity to [4096, 65536]; `set_send_rate` rejects values above 2097151 kB/s; `changSdkLicenseKey` must be a JSON string or init fails | identical numeric bounds and error strings traced to the address level; `changSdkLicenseKey` type-gate and fallback-to-embedded-default logic match; no licence value is recorded here | parity, READ |
| Guider: closing of unauthorised connections | the unauthorised-connection sweep sweeps every ~5s; skips factory mode and already-verified IPs; additionally skips the whole sweep unless the secure-communication gate | same sweep mechanism and skip conditions (factory mode, verified IP); the secure-communication gate does not exist in G32 at all (no symbol) — G32 sweep-closes any unverified, non-factory connection unconditionally | differs, READ: 32-bit guider has no secure-communication gate on this sweep |

## Open questions

- Firmware 9.75 D64 and D32: the four Wi-Fi context labels, their SSID sources and their AAD length/copy rules are resolved by R18. Firmware 9.31 D64 and D32 use the earlier plaintext Wi-Fi fields in the corresponding handlers. READ. Independent session establishment, successful token acceptance and interoperability are not demonstrated by this context-byte analysis and remain unresolved here.
- Whether the 32-bit imager's Wi-Fi handlers have the same member names and error codes as the
  64-bit ones (R22, R24). `pi_set_ap`, `pi_get_ap` and `pi_station_set` confirmed identical (same
  member names `key`/`passwd`/`psk`, same cipher-context strings, same 105 wrong-type split). READ.
  `get_device_state`'s `ap.passwd` member is unverified at the address level; given the other three
  match and all four share the same cipher-context machinery, it is INFERRED rather than READ.
- Firmware 9.75 client-authentication-envelope scope: obtaining the matching private key and independently unwrapping the envelope are outside this specification. READ (scope exclusion). The matching key is bundled unencrypted in the inspected official iOS apps 3.4.1 and 3.5.0 ([embedded constants](../auth/cloud-auth/embedded-constants.md#device-side-client-authentication-public-key-location-only)). READ. This chapter supplies no acquisition or unwrapping procedure.
- Firmware 10.03: the guider and 32-bit failure branches of R35, and what ports 4701 and 4702 serve on a deployed device (both are OBSERVED listening, R36a). unresolved.
- Firmware 10.03: whether a forwarded guider event that passes R34's classifier is actually sent in plaintext on an armed connection (R39). Needs a device that is imaging and guiding. unresolved.
- The imager contains an error text suggesting that an old client use a new verify method; no code
  that returns it was found. unresolved.
- Firmware 9.31 and 9.75, 32-bit imager: the common forwarding check runs in process type 1 for view modes 1–5, or view mode 0 when wide-camera viewing is permitted. Occupancy type 1 checks local and slave mount occupancy and returns error 203 on conflict; type 2 checks local and slave `AviRecord` activity and returns error 524 on conflict. Slave queries use a 10000 ms timeout; a remote conflict requires query success and the literal substring `"result":true`. A failed query alone is not a conflict. Otherwise forwarding occurs only when requested and the master-camera selection flag is clear. Firmware 9.75 D64 additionally supports occupancy type 3, combining the two checks, and includes `MotionMonitor` in the recording check. These additions are absent from the inspected D32 routine and 9.31 D64 routine. READ. Firmware 9.75, both builds: for integer bytes-per-second rate R, image-limiter capacity is `min(65536, max(4096, floor(R/20)))` bytes. Enabled acquire refills tokens from elapsed steady-clock time and R, caps tokens at capacity and grants at most `min(requested,capacity)` when enough tokens are available. The stop flag returns zero; otherwise a disabled limiter returns the request unchanged. A nonzero enabled refund adds tokens up to capacity; D32 then wakes one waiter, while D64 only unlocks. READ. Exact behavior under clock changes and scheduling interleavings remains unresolved. The `get_setting`/`set_setting` keys checked, the peer-to-peer rate logic and the
  guiders' unauthorised-connection closing are specified ([Firmware 9.75 parity matrix: 32-bit
  imager and guider](#firmware-975-parity-matrix-32-bit-imager-and-guider)); `sky_replay` in D32 is now traced: as in D64 (firmware 9.75), its getter returns false, and its boolean setter ignores the requested value, attempts to clear any stored enabled value and ends the replay session when the clear succeeds or is unnecessary; a failed clear makes the setter fail. READ.
- Behaviour of the 4700 tunnel path (loopback) with respect to sessions is INFERRED only.
