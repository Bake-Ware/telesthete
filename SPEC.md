# Telesthete Wire Protocol Specification v1.2

Telesthete is a lightweight, encrypted, peer-to-peer transport library.
This document defines the byte-level wire format for all communication.

**Design principles:** Binary wire format. UDP primary, AF_UNIX for
same-host peers, WebTransport for browsers, WebSocket as the legacy
fallback. PSK-based encryption. No timestamps from peers — receiver
stamps on arrival. Simple enough to implement a minimal client in
~200 LOC in any language. The same 27-byte frame rides every transport
unchanged, so a peer is defined by the frame it speaks, not the socket
it speaks it on.

---

## 1. Frame Format

Every Telesthete packet on the wire has the same outer frame:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                         band_id (128 bits)                    |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| channel_type  |        channel_id             |               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+               +
|                                                               |
|                      sequence (64 bits)                       |
|                         +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         |                                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+                                     +
|                                                               |
|                    ciphertext (variable)                      |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Offset | Size    | Field          | Encoding       | Description                          |
|--------|---------|----------------|----------------|--------------------------------------|
| 0      | 16 B    | `band_id`      | raw bytes      | Cleartext. Relay routing identifier, and the key selector at an endpoint that holds many keys (§3.6). |
| 16     | 1 B     | `channel_type` | uint8          | Cleartext. Multiplexing selector.    |
| 17     | 2 B     | `channel_id`   | uint16 BE      | Cleartext. Sub-channel identifier.   |
| 19     | 8 B     | `sequence`     | uint64 BE      | Cleartext. Monotonic per-sender. Also used as AEAD nonce. |
| 27     | var     | `ciphertext`   | AEAD suite output (§3.2) | Encrypted payload + 16-byte auth tag. |

**Header size:** 27 bytes fixed.
**Minimum packet size:** 27 (header) + 16 (auth tag) + 0 (empty payload) = 43 bytes.
**Maximum packet size:** Bounded by UDP MTU (~1472 bytes on Ethernet), AF_UNIX kernel buffer (megabytes), or WebSocket frame limits.

### 1.1 Struct Pack Format

```
Big-endian: "!16s B H Q"
  16s = band_id (16 bytes)
  B   = channel_type (uint8)
  H   = channel_id (uint16)
  Q   = sequence (uint64)
```

---

## 2. Channel Types

| Value | Name      | Semantics                                | Phase |
|-------|-----------|------------------------------------------|-------|
| 0x00  | Control   | Band management, signaling. Not retransmitted, except that HELLO is retried under §4.11. | 1   |
| 0x01  | Stream    | Real-time, lossy, prioritized datagrams. | 1     |
| 0x02  | Channel   | Reliable, ordered byte streams (TCP-over-UDP). | 1  |
| 0x03  | Board     | Replicated LWW key-value state (§7).     | v1.2  |
| 0x04  | Drop      | Chunked, resumable file distribution (§8). | v1.2 |
| 0x05  | Route     | Hub route declaration (§10.1). Hub-consumed; never delivered to an application. | v1.2 |
| 0x06  | Addressed | Application datagram addressed by route id (§10.1): `channel_id` = destination route id, 0 = broadcast. Unreliable; plaintext is application-defined (no §6.1 header). | v1.2 |

A receiver **MUST drop** a frame whose `channel_type` it does not handle (an
undefined value, or a defined-but-unimplemented type such as Board/Drop). Peers
never handle Route: a Route frame that reaches a peer (e.g. relayed by a hub
that predates §10.1) is dropped like any unhandled type. Addressed is handled
only by an application that opts in (§10.1); a peer that doesn't drops it. It MAY
reject at parse time (never constructing a typed header) or at dispatch (no
registered handler); both are conformant, since the outcome — the frame is
discarded — is identical. This keeps `channel_type` forward-extensible.

---

## 3. Encryption

### 3.1 Key Material

All derived from a single Pre-Shared Key (PSK) string.

```
band_id  = SHA256(PSK)[:16]                          # 16 bytes, cleartext routing
base_key = HKDF-SHA256(salt="telesthete-v1",          # 32 bytes, per-cipher key
                        ikm=PSK,
                        info="encryption-" + cipher_id)
data_key = HKDF-SHA256(salt="telesthete-v1",          # 32 bytes, per-session data key
                        ikm=PSK,
                        info="encryption-" + cipher_id + "-session-" + epoch_be8)
```

`cipher_id` is the negotiated AEAD suite name (§3.2, e.g.
`"chacha20-poly1305"` or `"aes256-gcm"`). Binding key derivation to the
cipher means the ChaCha key and the AES key are distinct 32-byte values,
so a packet under one suite can never be confused with another on the
same band. `band_id` does **not** depend on the cipher — it is constant
per PSK, so the hub routes regardless of which suite a pair negotiates.

**Session-bound data key (v1.2).** Because the key is band-wide (every member
derives the same value from the PSK), a HELLO/HELLO_ACK is encrypted under the
`base_key`, but **every other packet is encrypted under a `data_key` that mixes
in the sender's session epoch (§4.3)** as a fixed 8-byte big-endian suffix
(`epoch_be8`). This closes the cross-session replay window: after a sender
restarts to a new epoch, packets captured from its previous session decrypt
under neither the new `data_key` nor the `base_key`, so a receiver — which
learns the sender's epoch from its HELLO and derives that sender's `data_key`
accordingly — rejects them. A data packet that arrives before the sender's
HELLO (epoch unknown) is dropped.

Both peers with the same PSK and the same negotiated cipher derive
identical `key`. The relay (Telesthetium) sees `band_id` for routing but
never possesses the PSK and cannot decrypt traffic.

A terminating endpoint (§10.2) is not a relay: it is a member of the band and
holds its PSK.

### 3.2 AEAD Construction

**Algorithm:** a negotiated AEAD suite (§3.5). Every conformant peer
MUST implement the baseline; the rest are optional:

| `cipher_id`         | Algorithm                          | Status             |
|---------------------|------------------------------------|--------------------|
| `chacha20-poly1305` | ChaCha20-Poly1305 (IETF, RFC 8439) | MANDATORY baseline |
| `aes256-gcm`        | AES-256-GCM                        | OPTIONAL           |

All suites share the same nonce, AAD, and 16-byte tag, so they are
drop-in for one another — only the cipher core differs. ChaCha20-Poly1305
is the baseline because it is the universal *software* AEAD (constant-time
everywhere, no hardware dependency, embedded-friendly, an IETF standard).
`aes256-gcm` is offered for peers that prefer a hardware-accelerated
(AES-NI) or browser-native (WebCrypto) path. New suites may be added to
the registry without a wire change; they are reached by capability (§12.5).

**Nonce:** 12 bytes (96 bits — the size both suites use). Constructed
from the 64-bit `sequence` number, zero-padded on the left:

```
nonce = 0x00000000 || sequence(8 bytes BE)
        ^^^^^^^^^^     ^^^^^^^^^^^^^^^^^^
        4 bytes zero   8 bytes sequence
```

A 96-bit nonce holds the monotonic 64-bit sequence with room to spare and
never repeats, so no extended-nonce (XChaCha-style) construction is needed
— Telesthete never uses random nonces.

**Associated Authenticated Data (AAD):** 3 bytes, not encrypted but
authenticated. It is passed to the cipher's real AAD parameter, NOT
prepended to the plaintext:

```
AAD = [channel_type (1B)] [channel_id high byte] [channel_id low byte]
```

**Ciphertext output:** Encrypted plaintext + a 16-byte auth tag
(Poly1305 for ChaCha20-Poly1305, GMAC for AES-256-GCM).

### 3.3 Security Notes

- **One sequence source per sender, shared across all channels/streams.** The
  nonce is derived from the sequence alone (§3.2) and the key is band-wide
  (§3.1, PSK-only — no per-sender component), so reuse of a sequence number
  under one key is catastrophic for any AEAD (keystream recovery + tag
  forgery). A sender therefore MUST draw every packet's sequence — Control,
  Stream, and Channel alike — from a **single** monotonic counter, never a
  per-channel one. (A per-channel counter starting at 0 would make Control
  seq 0 and the first Stream frame collide immediately.)
- **Counters MUST be CSPRNG-initialized (v1.2).** Because the key is shared by
  every band member, two senders that both started at 0 (or 1) would reuse
  `(key, nonce)` on their first packets. Each sender MUST seed its counter from
  a cryptographically secure RNG (a 63-bit start is RECOMMENDED, leaving ~2^63
  of headroom before wrap). This makes a cross-sender or cross-restart
  collision birthday-bounded and negligible rather than guaranteed. Sequences
  remain monotonically increasing per sender from that random start.
- The 64-bit sequence space is effectively inexhaustible; a sender MUST NOT let
  its counter wrap (re-key / re-handshake first).
- Receivers **MUST** reject packets whose sequence is at or below the
  per-(peer, channel_type, channel_id) high-water mark, and advance the mark on
  each accepted packet (replay protection; same freshness mechanism as §5.2).
  Because senders start at a random value, a receiver **MUST accept the first
  packet it sees from a peer at whatever sequence it carries** (establishing the
  mark), then require strictly increasing sequences. *(SHOULD → MUST in v1.2.)*
- **Restart handling.** A restarted sender picks a new random start that may
  fall below a receiver's existing high-water mark. To avoid a permanent
  lockout, HELLO/HELLO_ACK carry a monotonic `session` epoch (§4.3); a receiver
  that sees a **newer** epoch from a peer MUST rebase (clear) that peer's
  high-water marks, accepting the fresh session. An older/equal epoch does not
  rebase, so a replayed HELLO cannot roll the mark backward.
- Cipher negotiation (§3.5) is downgrade-resistant: HELLO/HELLO_ACK are
  encrypted under the mandatory baseline key, which an attacker without
  the PSK cannot forge or tamper. Telesthete has no anonymous key
  exchange, so the classic TLS downgrade attacks do not apply.
- **Receiver restart.** Replay protection holds only while the receiver
  remembers the peer's session: its epoch (§4.3) and its high-water marks.
  The data key depends on the sender's epoch alone (§3.1), and HELLO and
  HELLO_ACK are under the base key. So a receiver that has restarted accepts a
  replay of a session recorded before the restart, and delivers its messages
  again. In both directions, and on every channel type. The same is true of a
  receiver that has forgotten a peer in any other way. Examples: it dropped
  the peer's state on GOODBYE, or it keys peers by address and the replay
  comes from a new one. A receiver SHOULD keep a peer's epoch and high-water
  marks after a GOODBYE or an eviction for as long as it can. Telesthete does
  not otherwise prevent such a replay. An application whose messages cause
  actions must therefore do one of two things. It uses a fresh PSK for each
  session, one that no receiver accepts after it restarts. Or it carries its
  own freshness, for example unique message ids with an expiry, remembered by
  the receiver across restarts. This version of the protocol has no
  protection across a receiver's restart. Closing the gap needs a key
  derivation to which the receiver contributes, which this version does not
  have.

### 3.4 Local crypto profile (v1.1)

The frame format and AEAD construction are unchanged. For local trust
domains (single host, AF_UNIX), peers MAY use a fixed PSK of
`"telesthete-local"` (or empty string `""`) so all local processes
derive the same `band_id` and `key`.

The point is to keep one code path, not to imply security: any local
process with the same fixed PSK can spoof. The kernel's filesystem
permissions on the AF_UNIX socket path (§9.4) are the real access
control.

ChaCha20-Poly1305 of a 32-byte descriptor is ≤1 µs on a Cortex-A53.
Carving a separate "no-crypto" lane is not justified by profiling.

### 3.5 Cipher negotiation (v1.2)

The AEAD suite is negotiated **end-to-end per peer-pair** via the
mandatory capability handshake (§4.3, §12.5). It is NOT a per-transport
or per-hop property: the hub relays opaque ciphertext between peers that
may be on different transports and never decrypts, so both endpoints of a
conversation must share one suite.

Rules:

1. **Bootstrap.** HELLO and HELLO_ACK are ALWAYS encrypted with the
   mandatory baseline (`chacha20-poly1305`), so first contact always
   succeeds.
2. **Advertise.** Each peer's HELLO/HELLO_ACK carries an ordered
   `ciphers` list (highest preference first). It MUST contain
   `chacha20-poly1305`. A peer orders the list by what is best on its
   platform/transport — a browser/WebCrypto or AES-NI peer puts
   `aes256-gcm` first; an embedded peer puts `chacha20-poly1305` first.
   This is how "AES on the browser side, ChaCha elsewhere" emerges
   without binding a cipher to a transport.
3. **Select.** The chosen suite is the first entry in the *initiator's*
   `ciphers` list that the *responder* also lists. The responder echoes
   the chosen `cipher_id` in HELLO_ACK (`cipher` field) to commit it. If
   there is no overlap beyond the baseline, the baseline is used — it is
   mandatory, so selection never fails.
4. **Apply.** Every packet after the handshake completes uses the
   selected suite and its derived key (§3.1). Selection is session state
   per (peer, band); there is **no cipher identifier on the wire**,
   keeping the frame header and minimal clients simple.

A minimal client MAY implement only the baseline: it advertises
`["chacha20-poly1305"]` and interoperates with everyone.

### 3.6 Many keys on one endpoint

A PSK determines its `band_id` (§3.1), and every frame carries its `band_id` in
cleartext. An implementation MAY therefore hold many PSKs on one set of
transports and choose the key for a frame by its `band_id` before decrypting
it. Such an *endpoint*:

1. MUST drop a frame whose `band_id` it holds no key for, without attempting
   decryption.
2. MUST, once a key has been removed, neither decrypt nor deliver any further
   frame bearing that key's `band_id`.
3. Treats each key as an independent band: its own peers, session state, replay
   watermarks and sequence source (§3.3). It keeps a key's session epochs and
   watermarks for as long as it holds the key, also after a GOODBYE or an
   eviction.

Peers see nothing different: each sees an ordinary band.

---

## 4. Control Channel (type 0x00)

**channel_id:** Always 0.

### 4.1 Plaintext Payload (inside ciphertext)

JSON-encoded UTF-8 string:

```json
{
  "type": <uint8>,
  "payload": { ... }
}
```

### 4.2 Control Message Types

| Value | Name          | Direction   | Description                          |
|-------|---------------|-------------|--------------------------------------|
| 0x01  | HELLO         | peer→peer   | Initial introduction                 |
| 0x02  | HELLO_ACK     | peer→peer   | Acknowledgment of HELLO              |
| 0x03  | KEEPALIVE     | peer→peer   | Heartbeat (broadcast to all peers)   |
| 0x04  | FOCUS_CHANGE  | peer→peer   | Focus state change (KVM application) |
| 0x05  | METACONTROL   | peer→peer   | Settings/config sync                 |
| 0x06  | GOODBYE       | peer→peer   | Graceful disconnect                  |
| 0x07  | KEYFRAME_REQ  | consumer→producer | Request a fresh INIT+IDR for a Stream (v1.2) |
| 0x08  | RATE_HINT     | consumer→producer | Bitrate / loss feedback for a lossy Stream (v1.2) |

Receivers MUST ignore Control messages with an unrecognized `type`.
This makes new message types (e.g. 0x07/0x08) forward-compatible: an
older peer silently drops them rather than erroring.

### 4.3 HELLO (0x01)

```json
{"type": 1, "payload": {"hostname": "machine-name",
                         "capabilities": ["af-unix", "webtransport"],
                         "ciphers": ["aes256-gcm", "chacha20-poly1305"],
                         "session": 1737158400123}}
```

`capabilities` and `ciphers` are **mandatory** as of v1.2 — capability
announce is foundational (§12.5). `ciphers` is an ordered preference list
and MUST contain the baseline `chacha20-poly1305` (§3.5). HELLO itself is
always encrypted with the baseline suite. A peer that omits these fields
is non-conformant.

`session` is a monotonic per-sender epoch (v1.2) that **MUST strictly increase
on every restart**. It keys the sender's `data_key` (§3.1) and lets a receiver
rebase replay high-water marks after that peer restarts (§3.3): a HELLO or
HELLO_ACK bearing a **newer** epoch than last seen from the peer re-derives its
`data_key` and rebases its marks (accepting the peer's fresh CSPRNG-seeded
sequence), while an older or equal epoch does not — so a replayed HELLO cannot
roll a mark backward or re-key to a stale session. A peer that omits `session`
is treated as epoch 0.

Milliseconds since the Unix epoch satisfy the requirement on a roughly-synced
clock. A host whose clock may step backward or start unset (embedded / no-RTC
devices) MUST persist a monotonic value across restarts, e.g.
`max(last_saved + 1, now_ms)`; otherwise a peer that saw a higher epoch will
refuse to rebase and lock the restarted sender out until its session ages off.

### 4.4 HELLO_ACK (0x02)

```json
{"type": 2, "payload": {"hostname": "responder-name",
                         "capabilities": ["..."],
                         "ciphers": ["..."],
                         "cipher": "aes256-gcm",
                         "session": 1737158400456}}
```

`capabilities` and `ciphers` semantics match §4.3 (mandatory). The
responder additionally sets `cipher` to the single `cipher_id` it has
selected per §3.5, committing the suite both peers use for the rest of
the session.

### 4.5 KEEPALIVE (0x03)

```json
{"type": 3, "payload": {}}
```

Sent every 5 seconds. Peer is considered dead after `PEER_TIMEOUT` without a
word from it: by default 3 missed intervals (15s).

`PEER_TIMEOUT` is a default, not a fixed constant. An implementation MAY let
the application set a longer or shorter one per band or per peer. It is a local
decision, never sent and with no effect on the wire, so peers with different
values interoperate; but each side applies its own, so the side with the
shorter wait is the one that ends the link. An application that needs a longer
wait sets it on both sides, and agrees on it by its own means.

### 4.6 FOCUS_CHANGE (0x04)

```json
{"type": 4, "payload": {"focused_peer": "hostname-or-null"}}
```

### 4.7 METACONTROL (0x05)

```json
{"type": 5, "payload": {"key": "value", ...}}
```

Freeform settings dictionary. Application-defined.

### 4.8 GOODBYE (0x06)

```json
{"type": 6, "payload": {}}
```

### 4.9 KEYFRAME_REQ (0x07) — v1.2

```json
{"type": 7, "payload": {"stream_id": <uint16>}}
```

Sent by a Stream **consumer** to the **producer**. The producer SHOULD
emit a fresh `INIT` followed by a `KEYFRAME` (§5.4.1) for the named
`stream_id` at its next opportunity.

This is the recovery path for lossy video. Because Streams are
fire-and-forget (§5.2, watermark drop), a consumer that loses the
packets carrying a reference frame cannot decode subsequent deltas; it
requests a new IDR rather than stalling. This is the role WebRTC fills
with PLI/FIR. Carried on Control (reliable), so the request itself is
not subject to Stream drop.

Honored only by peers advertising the `keyframe-req` capability
(§12.5). A producer that does not advertise it MAY still emit keyframes
on its own cadence.

### 4.10 RATE_HINT (0x08) — v1.2

```json
{"type": 8, "payload": {"stream_id": <uint16>, "target_bps": <uint32>, "loss": <float 0..1>}}
```

Consumer→producer feedback for **application-level congestion control**
of a lossy Stream. `target_bps` is the consumer's suggested encoder
bitrate ceiling; `loss` is the observed fraction of dropped packets
since the last hint (0.0–1.0). The producer SHOULD adapt its encoder
accordingly. Advisory; a producer MAY clamp or ignore.

Rationale: reliable Channels inherit QUIC/Channel congestion control,
but lossy Streams (§5, and WebTransport datagrams §9.6) are never
retransmitted and have no built-in rate feedback. RATE_HINT is the
deliberate, minimal substitute — the application closes the loop the
transport intentionally leaves open. Honored only with the `rate-hint`
capability (§12.5).

### 4.11 Reconnection (optional)

A peer that implements reconnection:

1. Treats every address it was asked to connect to as a *target* for as long as
   the band runs.
2. Until it has received a HELLO or HELLO_ACK from a target, resends HELLO to it
   after 0.5 s, 1 s, 2 s, 4 s and then every `KEEPALIVE_INTERVAL`. Each resend
   is a new packet under a fresh sequence, carrying the same session epoch.
3. Considers a target lost when nothing authenticated has arrived from it for
   `PEER_TIMEOUT`; evicts it as §4.5 says and resumes step 2.
4. On receiving, from any peer, a HELLO or HELLO_ACK with a newer session epoch
   (§4.3), or a GOODBYE, resets every Channel it has with that peer (§6.7).

Every peer, with or without reconnection, MUST answer a HELLO with a HELLO_ACK,
including a repeated HELLO with an epoch equal to the last one seen (the
reference libraries already do). A HELLO with an older epoch is still ignored
(§4.3).

---

## 5. Stream Channel (type 0x01)

Real-time, lossy, prioritized datagrams. Fire-and-forget.
No retransmission. Late packets dropped via high-water mark.

**channel_id:** Caller-chosen stream identifier (0-65535).

### 5.1 Plaintext Payload — v1.0 (default)

```
Offset  Size  Field
0       1 B   priority          uint8, 0=highest, 255=lowest
1       var   data              application payload
```

### 5.2 Receive Behavior

Receiver tracks the highest sequence number seen per (peer, stream_id).
Packets with `sequence <= watermark` are silently dropped.
This ensures only the freshest data is delivered.

### 5.3 Multiplexing Priority

When multiple Streams are active, the send loop services them in
priority order (lowest priority value first). This ensures latency-
critical streams (e.g., HID at priority 0) are never starved by
bulk streams.

### 5.4 StreamHeader payload format (v1.1)

When a sender advertises capability `dmabuf-v1` (§12.5), Stream
payloads MAY use an extended layout that begins with an 8-byte
`StreamHeader` in place of the §5.1 priority byte. The new layout
allows transmission of GPU buffer descriptors and explicit frame
boundaries.

```
Offset  Size  Field
0       1 B   flags        bitfield (StreamFlags, see §5.4.1)
1       3 B   reserved     must be zero
4       4 B   frame_id     uint32 BE, monotonic per logical frame window
8       var   data         flag-dependent (NAL bytes, dmabuf descriptor, etc.)
```

A receiver determines which layout is in use by checking whether the
sending peer advertised `dmabuf-v1`. v1.0 peers and v1.1 peers without
the capability continue to use §5.1.

Priority handling under the v1.1 layout: per-stream priority is
configured out-of-band (e.g. METACONTROL or per-stream API agreement)
rather than per-packet. Implementations that need wire-level priority
SHOULD continue using §5.1.

#### 5.4.1 StreamFlags bitfield

```
Bit 0  INIT          payload is codec init data (e.g. SPS+PPS, Annex-B framed)
Bit 1  KEYFRAME      payload is a keyframe / IDR slice
Bit 2  END_FRAME     last packet of this `frame_id`
Bit 3  FRAGMENT_CONT continuation of the previous packet's payload
                     (same `frame_id`); receiver appends bytes without
                     prepending a fresh codec start code
Bit 4  DMABUF        payload is a dmabuf descriptor (§5.4.2), not codec bytes
Bit 5  WITH_FENCE    ancillary fd list ends with a sync_file release fence
Bit 6  REUSE         producer hint: same dmabuf as previous frame
Bit 7  EXTENDED      reserved; parsers that don't understand the
                     extension MUST drop the packet
```

Receivers MUST reject packets with `DMABUF`, `WITH_FENCE`, or `REUSE`
set when they have not advertised the corresponding capability.

#### 5.4.2 dmabuf descriptor (DMABUF flag set)

When `flags & DMABUF`, the Stream payload after the 8-byte
StreamHeader is a fixed-layout descriptor:

```
Offset  Size  Field
0       4 B   width            uint32 BE
4       4 B   height           uint32 BE
8       4 B   fourcc           uint32 LE   (DRM convention; e.g. 'XR24' = 0x34325258)
12      8 B   modifier         uint64 BE   (DRM modifier; LINEAR=0, INVALID=0x00FFFFFFFFFFFFFF)
20      1 B   plane_count      uint8       (1..4)
21      1 B   fd_count         uint8       (1..4 plus optional fence)
22      var   plane[i]:        9 B each
              offset           uint32 BE
              stride           uint32 BE
              fd_index         uint8       (0..fd_count-1)
```

Total payload size (including the StreamHeader): `8 + 22 + 9 *
plane_count` bytes. Multi-plane formats (NV12, YUV420) may share a
single fd via differing `offset`/`stride` values.

The actual `fd_count` file descriptors arrive in a single
`SCM_RIGHTS` ancillary message on the same `recvmsg`. They MUST be
in the same order as `fd_index` references them. Only valid on
AF_UNIX transport (§9.4); UDP cannot carry fds.

If `flags & WITH_FENCE`, the **last** fd (index `fd_count - 1`) is
a `sync_file` for read-after-write GPU synchronization. The
consumer MUST wait on that fence before sampling the dmabuf. This
fd is **not** a plane; planes only reference fd_index ∈
`[0, fd_count - 2]` in this case.

If `flags & REUSE`, `fd_count` MUST be 0 (or 1 if WITH_FENCE is
also set, carrying only the new fence). The consumer is required
to have cached the dmabuf import keyed on the descriptor; the
producer is asserting the buffer contents have been updated in
place but the underlying GEM object is the same.

Receiver-side caching: import the dmabuf as a `VkImage` via
`VK_EXT_external_memory_fd` + `VK_EXT_image_drm_format_modifier`,
and cache the import keyed on `fstat(fd).st_dev` and `st_ino`. This
is the wlroots model; reused buffers cost a `fstat` per frame, not
a re-import.

`fourcc` is little-endian by DRM tradition (the four ASCII bytes
'X', 'R', '2', '4' are stored as `0x34325258` so `read32_le` yields
'XR24'). Spec the field as LE explicitly to avoid a foot-gun.

### 5.5 Consuming codec Streams (decoder mapping) — v1.2

This subsection is informative. The §5.4.1 flags exist precisely to
drive a generic hardware video decoder, so the mapping is specified to
keep producers and consumers honest. The canonical browser consumer is
the WebCodecs `VideoDecoder`, but the same shape applies to any
push-style decoder (`avcodec`, VideoToolbox, MediaCodec).

A §5.4 Stream with the `DMABUF` flag **clear** carries a decoder-ready
elementary stream. Reassemble and submit per `frame_id`:

| StreamHeader state | Decoder action |
|--------------------|----------------|
| `INIT`             | Configure the decoder. Annex-B in-band SPS/PPS → WebCodecs `configure({codec})` with no `description` (annex-b mode); e.g. `avc1.640028`, `hev1.1.6.L93.B0`, `av01.0.08M.08`. |
| `KEYFRAME`         | First chunk after INIT; submit as a **key** access unit (`EncodedVideoChunk{type:'key'}`). |
| neither, not `INIT`| Delta access unit (`{type:'delta'}`). |
| `FRAGMENT_CONT`    | Append bytes to the in-progress `frame_id` buffer without inserting a new start code. |
| `END_FRAME`        | The `frame_id` is complete; submit exactly one chunk to the decoder. |

**Loss handling.** Watermark drop (§5.2) means a consumer may receive a
delta whose reference frame never arrived. On a decode error or a
detected `frame_id` gap across a non-keyframe boundary, the consumer
MUST discard deltas until the next `KEYFRAME` and SHOULD send a
`KEYFRAME_REQ` (§4.9). Do not feed a decoder deltas with a missing
reference; you get corruption, not recovery.

**Why this beats bridging to WebRTC for the browser edge.** The
producer hardware-encodes once (e.g. NVENC); the browser
hardware-decodes the same elementary stream via WebCodecs and renders
the `VideoFrame` to a canvas / WebGL texture. No SDP, no SRTP, no
transcode — the bytes on §9.6 WebTransport datagrams are already what
the decoder wants. Audio rides a parallel Stream and is fed to
`AudioDecoder` the same way. Input returns on a Stream at priority 0
(§5.3); decoder feedback returns on Control (§4.9, §4.10).

---

## 6. Channel (type 0x02)

Reliable, ordered byte streams with flow control. TCP semantics
implemented in userspace over UDP.

**channel_id:** Negotiated between peers (0-65535).

### 6.1 Plaintext Payload (inside ciphertext)

```
Offset  Size  Field
0       1 B   flags             bitfield (see below)
1       8 B   ack_num           uint64 BE, next channel seq expected (cumulative ACK)
9       2 B   window            uint16 BE, receiver's available window (packets)
11      8 B   seq               uint64 BE, channel sequence of this frame (v1.2)
19      var   data              application payload (may be empty for pure ACKs)
```

**Why an inner `seq` (v1.2).** The outer packet sequence (§1) is the AEAD
nonce and MUST be drawn from the sender's one shared per-session
`SequenceSource` (§3.3) — shared across every channel and stream — so it
is strictly increasing but NOT contiguous per channel, and it can never
be reused. Reliability therefore tracks this inner `seq` instead:
0-based, contiguous per (channel, direction). SYN, FIN, and data frames
consume one `seq` each; pure ACKs carry the next unconsumed value
without consuming it. `ack_num` cumulatively acknowledges every frame
with `seq < ack_num` (the §6.3 diagram's seq/ack numbers refer to these
inner values). A retransmission re-encrypts the same (flags, seq, data)
under a **fresh** outer sequence — retransmitting under the original
outer sequence with an updated `ack_num`/`window` would be nonce reuse.
Receivers de-duplicate by inner `seq`.

### 6.2 Flags

```
Bit 0 (0x01): SYN   — Open connection
Bit 1 (0x02): FIN   — Close connection
Bit 2 (0x04): ACK   — Acknowledgment
Bit 3 (0x08): RST   — Reset connection
Bits 4-7:     Reserved (must be 0)
```

### 6.3 Connection Lifecycle

```
Initiator                           Responder
    |                                   |
    |--- SYN (seq=0) ----------------->|
    |                                   |
    |<-- SYN+ACK (seq=0, ack=1) -------|
    |                                   |
    |--- ACK (ack=1) ----------------->|
    |                                   |
    |        ESTABLISHED                |
    |                                   |
    |--- DATA (seq=1) ---------------->|
    |<-- ACK (ack=2) ------------------|
    |                                   |
    |--- FIN ------------------------->|
    |<-- ACK + FIN --------------------|
    |                                   |
    |        CLOSED                     |
```

### 6.4 Reliability

- Sliding window flow control (default window: 32 packets).
- Out-of-order frames buffered and reordered by inner `seq` (§6.1).
- Unacknowledged frames retransmitted after RTO (default: 500ms), each
  retransmission re-encrypted under a fresh outer sequence (§6.1). A sender
  MAY wait longer before each further retransmission of the same frame; one
  whose `PEER_TIMEOUT` is set longer than the default (§4.5) SHOULD, so that a
  peer that stood still does not wake to many copies of each frame.
- Maximum frame data: 1024 bytes (larger messages use §6.6).

### 6.5 States

```
CLOSED → SYN_SENT → ESTABLISHED → FIN_SENT → CLOSED
                ↑                       ↓
                └── (incoming SYN) ─────┘
```

### 6.6 Message fragmentation (v1.2)

A logical message larger than one packet's payload is split into chunks,
each carried inside its own Channel frame and AEAD-encrypted
independently. The fragmentation envelope is the **first bytes of the
Channel plaintext** (inside the ciphertext), ahead of the chunk data:

```
Offset  Size  Field
0       1 B   version       0x01
1       16 B  fragment_id   random per logical message
17      2 B   seq           uint16 BE, 0-based chunk index
19      2 B   total         uint16 BE, total chunk count (>= 1)
21      var   data          raw chunk bytes
```

- Envelope overhead is `FRAG_HEADER_LEN = 21` bytes; max chunk data is
  `MAX_CHUNK_PAYLOAD = MAX_CHANNEL_DATA - 21 = 1003` bytes.
- A message that fits one chunk (including the empty message) still uses
  the envelope with `seq=0, total=1`, so the parser stays stateless.
- At most 65535 chunks per message.

**Reassembly:** buffer chunks by `fragment_id`; emit the concatenation in
`seq` order once `total` distinct chunks have arrived. Receivers MUST drop
chunks shorter than the header, or with `version != 0x01`, `total == 0`,
or `seq >= total`; ignore duplicate `seq`; and reset a buffer if a
`fragment_id`'s `total` changes mid-message (corrupt sender). Bound
memory: cap concurrent in-flight messages (reference: 256, evict oldest)
and discard partial reassemblies older than a timeout (reference: 30 s).
Receivers SHOULD also drop a chunk of a multi-chunk message whose data
exceeds `MAX_CHUNK_PAYLOAD`, drop chunks declaring a `total` above a local
cap (reference: 16384, ~16 MB), and MAY bound total buffered bytes across
partial messages (evicting the oldest). A single-chunk message
(`total = 1`) is never buffered and is exempt from the per-chunk cap; its
size is bounded by the carrying datagram. A receiver that evicts a partial
message SHOULD remember its `fragment_id` until the timeout and drop its
later chunks: the message can no longer complete, and re-buffering its
tail would evict live messages in turn. A receiver whose senders are known
(the reference Channel and Board) SHOULD set its caps from the sender's
chunk size rather than the defaults, so that every message the sender can
emit is accepted (reference: `Fragmenter.reassembler()` /
`Reassembler::for_chunk_size`, bounded by a 64 MiB byte budget).

Streams (§5) do NOT use this envelope; they fragment codec frames with
the §5.4.1 `FRAGMENT_CONT` flag instead. This envelope is for Channel
messages only.

### 6.7 Channel lifecycle

(a) **Identity.** A Channel is identified by the pair (peer, `channel_id`). An
implementation MAY allow a `channel_id` to be used with only one peer at a time
in a band.

(b) **Accepting.** On receiving a SYN for a `channel_id` it has no Channel for,
from a peer whose session it knows, a peer MAY create the Channel in CLOSED,
hand it to the application, and process the SYN (§6.5). A peer that does not
accept drops the frame.

(c) **Reset.** Resetting a Channel sets it to CLOSED, sets both inner sequences
to 0, discards queued, unacknowledged, out-of-order and partially reassembled
data, and stops retransmission. It leaves the §3.3 outer watermark alone. The
Channel can be opened again (d). A peer resets a Channel when the peer at the
other end starts a new session or says GOODBYE (§4.11 step 4), when it receives
RST, and when it gives up retransmitting (g). The application should be told.

(d) **Reopening.** A CLOSED Channel may be opened again. Its SYN uses inner
sequence 0. A Channel in CLOSED that receives a SYN takes the SYN's sequence as
the start of the peer's sequence space (expects `seq + 1` next).

(e) **New incarnation.** A Channel in ESTABLISHED or FIN_SENT that receives a
SYN without ACK, after the peer has acknowledged this side's SYN or SYN+ACK,
resets (c) and then processes the SYN as in CLOSED. Before that acknowledgement
the SYN is a retransmission and is answered as before.

(f) **RST.** A peer that receives an authenticated frame carrying data or FIN
for a Channel it holds in CLOSED, or holds no Channel for, SHOULD answer with
RST: flags `0x08`, `ack_num` 0, `window` 0, `seq` 0, no data. RST consumes no
sequence and is never retransmitted. A peer MUST NOT send RST in answer to a
SYN, a pure ACK, or an RST.

(g) **Giving up.** A sender that stops retransmitting after a bounded number of
attempts resets the Channel (c) instead of leaving it unusable. Where the
application set a `PEER_TIMEOUT` (§4.5), the sender goes on for at least that
long before it gives up.

A peer that implements none of (b) to (g) interoperates as before. A peer that
implements them interoperates with one that does not; the old peer simply does
not recover where it did not recover before.

---

## 7. Board (type 0x03) — v1.2

Replicated key-value state across all peers in a Band: a last-writer-wins
map that converges without coordination. Board frames are fire-and-forget
datagrams like Streams; idempotent merges plus periodic anti-entropy make
per-packet reliability unnecessary.

**channel_id:** board identifier (0-65535); one replicated map per board.

### 7.1 Plaintext Payload (inside ciphertext)

JSON envelope, like Control (§4.1): `{"type": <u8>, "payload": {...}}`.

### 7.2 Message Types

```
0x01 SET       {"key": str, "value": <json>, "ts": [lamport, actor],
                "deleted": bool}
0x02 DIGEST    {"count": int, "hash": hex}     # anti-entropy probe
0x03 SYNC_REQ  {}                              # digest mismatch -> full sync
0x04 SNAPSHOT  {"entries": [SET-payload, ...]}
```

### 7.3 Merge Rule (LWW)

Each entry carries a timestamp `[lamport, actor]` — a Lamport clock plus
the writer's hostname as a total-order tiebreak. An incoming entry
replaces the local one iff its `(lamport, actor)` is strictly greater
(tuple comparison). Local writes bump the board's Lamport clock; every
merge advances it to `max(local, incoming)`. Deletes are tombstones
(`deleted: true`, value null) so they propagate; tombstone GC is out of
scope for v1.2.

### 7.4 Anti-entropy

Every DIGEST interval (reference: 10 s) a peer broadcasts DIGEST with the
entry count and a hash: SHA-256 over the sorted-by-key concatenation of
`key || lamport_be8 || actor || deleted_byte` for every entry, hex-encoded.
A receiver whose own digest differs replies SYNC_REQ; the prober answers
with SNAPSHOT (fragmented with the §6.6 envelope when it exceeds one
packet's budget — Board SNAPSHOT is the only Board message that uses the
envelope, flagged by making every SNAPSHOT ride it, even single-chunk).
Value bytes are deliberately excluded from the digest: `(lamport, actor)`
uniquely versions an entry, so equal timestamps imply equal values.

---

## 8. Drop (type 0x04) — v1.2

Chunked, resumable file distribution. Receiver-driven: the receiver asks
for exactly the chunk ranges it lacks, which makes resume-after-restart
free (persist which chunks you hold, re-request the rest) and keeps the
sender stateless beyond the file itself.

**channel_id:** drop identifier (0-65535); one file per drop.

### 8.1 Frames

First byte is the frame type. Types 0x01/0x02/0x04 carry a JSON body;
CHUNK is binary.

```
0x01 OFFER     JSON {"name": str, "size": int, "chunk_size": 1024,
                     "total_chunks": int, "sha256": hex}
0x02 REQUEST   JSON {"ranges": [[start, end], ...]}   # end exclusive,
                     chunk indexes; a range spans at most 64 chunks
0x03 CHUNK     index uint32 BE || chunk bytes
0x04 DONE      JSON {"sha256": hex}                   # receiver's verdict
```

### 8.2 Flow

```
Sender                              Receiver
  |--- OFFER ----------------------->|          (announce)
  |<-- REQUEST [[0,64]] -------------|          (pull missing)
  |--- CHUNK 0..63 ----------------->|
  |<-- REQUEST [[64,128]] -----------|
  |          ...                     |
  |<-- DONE {sha256} ----------------|          (verified)
```

- `chunk_size` is 1024 bytes (the §6.4 frame-data budget); the final
  chunk may be short. `total_chunks = ceil(size / chunk_size)`.
- The receiver re-REQUESTs chunks that do not arrive within a timeout
  (reference: 1 s per outstanding range); lost CHUNKs need no sender
  state. At most one window (64 chunks) SHOULD be outstanding.
- On completion the receiver hashes the assembled file; DONE reports the
  hex digest, which the sender compares against the OFFER's. A mismatch
  is reported to the application (re-transfer is an application call).
- OFFER is re-sent with the same drop_id to resume; a receiver that
  recognizes `(name, size, sha256)` re-requests only what it lacks.

---

## 9. Transport Layer

### 9.1 UDP (Primary)

Default transport for cross-host peers. One socket per peer, all channel types multiplexed.

**Send loop priority order:**
1. Control — always first
2. Stream — ordered by stream priority field
3. Channel — fair-queued across open channels
4. Board — lowest data priority
5. Drop — yields to everything

### 9.2 LAN Discovery

UDP broadcast. Packet format:

```
Offset  Size  Field
0       4 B   magic             0x54454C45 ("TELE")
4       1 B   version           = PROTOCOL_VERSION (§12.4)
5       1 B   hostname_len      uint8
6       var   hostname          UTF-8, hostname_len bytes (no terminator)
6+len   2 B   port              uint16 BE, listening port
```

Broadcast interval: 5 seconds. Duplicate detection by (hostname, ip, port).
There is a single wire version number (§12.4); this field carries it so a
peer can ignore broadcasts it cannot speak. The hostname is
length-prefixed (v1.2; earlier drafts said null-terminated) so the
parser needs no scan and embedded-NUL hostnames cannot desynchronize the
port field. Trailing bytes after the port MUST be ignored
(forward-extensible).

### 9.3 WebSocket (fallback)

For networks that block UDP and for clients without WebTransport (§9.6). A
client connects outbound over WSS, normally on TCP 443, to a *server*: a relay
(§10) or a terminating endpoint (§10.2). The client takes the whole URL from
its configuration. The reference relay serves the path `/band` (configurable);
other servers SHOULD use it too.

Both directions:

- Each Telesthete frame is one **binary** WebSocket message. No length prefix:
  the message preserves the boundary. Receivers ignore text messages and binary
  messages shorter than `MIN_PACKET_SIZE`.
- A connection carries one band. A client in several bands opens one connection
  per band.

A server:

- accepts the upgrade on its path whatever the query string, and requires no
  subprotocol, extension or particular `Origin`; it answers other paths with an
  HTTP error (the reference relay: 404);
- learns the connection's band from its first frame and sends nothing to the
  connection before that frame. It MAY drop later frames naming another band
  (the reference relay does);
- answers pings. It SHOULD close a connection that has sent nothing, pongs
  included, for 60 s, and MAY ping a quiet one (the reference relay pings every
  20 s);
- may close a connection at any time. Close status codes carry no meaning in
  this protocol; the reference relay sends none.

A client:

- sends a frame, normally HELLO, as soon as the connection opens;
- answers pings;
- on any close or error, reconnects with exponential backoff and jitter, and
  sends HELLO on each new connection. Frames sent while disconnected are lost,
  as on UDP; Channels retransmit;
- MAY also drop and replace a connection on which nothing has arrived for
  several `KEEPALIVE_INTERVAL`s, as TCP can take minutes to report a path that
  is gone. One whose `PEER_TIMEOUT` is set longer than the default (§4.5)
  SHOULD;
- treats every frame on the connection as coming from one peer, the server's
  address. Through a relay that address stands for every other member of the
  band (§10); at a terminating endpoint it is the endpoint.

**Caveat (the reason §9.6 exists):** WebSocket runs over TCP. A lossy Stream
(§5) carried over TCP is silently turned reliable and in-order — a single lost
segment head-of-line-blocks every Channel and Stream multiplexed on that socket,
and "drop the late frame" (§5.2) becomes "retransmit the frame you wanted
dropped." Acceptable on a LAN with near-zero loss; pathological for real-time
video over a lossy path. Prefer §9.6 WebTransport whenever the client supports
it; fall back to §9.3 only when it does not.

### 9.4 AF_UNIX (v1.1)

Default for same-host Stream/Control traffic. Same frame format (§1),
same AEAD (§3, with the local profile of §3.4).

- **Socket type:** `SOCK_SEQPACKET` (preserves message boundaries,
  ordered, no fragmentation under load). `SOCK_DGRAM` permitted but
  not recommended; ordering is not guaranteed when the kernel receive
  buffer fills.
- **Address:** filesystem path
  `$XDG_RUNTIME_DIR/telesthete/<band_id_hex>.sock`. The server binds;
  clients connect. Permissions on the directory are the primary
  access control.
- **Discovery:** §9.2 LAN broadcast does not apply. Local clients
  enumerate `$XDG_RUNTIME_DIR/telesthete/` and connect by name.
- **Datagrams:** a single AF_UNIX message carries one Telesthete
  packet. No 1472-byte MTU; size is bounded only by the kernel
  socket buffer (megabytes, tunable via `net.unix.max_dgram_qlen`
  and `SO_SNDBUF`).
- **Reception:** peers MUST use `recvmsg` (not `recvfrom`) so that
  `SCM_RIGHTS` ancillary messages can arrive with a Stream packet.
  Allocate a control buffer of at least
  `CMSG_SPACE(sizeof(int) * MAX_FDS_PER_PACKET)` where
  `MAX_FDS_PER_PACKET = 5` (4 planes + 1 fence).
- **Cleanup:** leaked dmabuf fds in dropped packets are a real risk.
  Receivers SHOULD wrap incoming fds in an `OwnedFd` (or
  language-equivalent) on parse so dropped messages close them.

### 9.5 Send-loop priority across transports (v1.1)

When a peer maintains both a UDP socket and an AF_UNIX socket (e.g.
local cockpit + remote source), the send loop services AF_UNIX peers
first within each priority class. Rationale: local peers have lower
steady-state queue depth and tighter latency budgets; favouring them
does not starve UDP because UDP traffic is already gated by network
MTU and ACK pacing.

This is a SHOULD, not a MUST. Implementations that maintain only one
transport at a time can ignore it.

### 9.6 WebTransport (Preferred browser/edge transport) — v1.2

WebTransport (HTTP/3 over QUIC) is the preferred transport for any peer
that cannot open a raw UDP socket — first and foremost the browser, but
also any HTTP/3-reachable client behind a proxy. It is the browser-side
analogue of Telesthete's own duality: QUIC gives the browser
**unreliable datagrams** *and* **reliable ordered streams**, encrypted,
multiplexed without cross-stream head-of-line blocking. That is a near
1:1 fit with Stream and Channel, and it does not have §9.3's TCP
problem.

**Connection.** Outbound to the Telesthetium hub (or a host terminating
HTTP/3 directly) over UDP/443, ALPN `h3`:

```
https://<hub-or-host>/telesthete?band=<band_id_hex>
```

The server matches the `band_id` exactly as the UDP/WS relay does
(§10) — it routes opaque ciphertext and never holds the PSK. A peer
authenticates the *transport* with TLS (public CA cert), or, for direct
host-terminated WebTransport with a self-signed cert, via the browser
`serverCertificateHashes` mechanism (ECDSA P-256, validity ≤ 14 days —
a browser constraint, not ours).

A terminating endpoint (§10.2) may serve WebTransport with the same carrier
mapping; this addendum does not specify it further.

**Channel-type → WebTransport mapping:**

| Telesthete         | WebTransport carrier                                  | Framing |
|--------------------|------------------------------------------------------|---------|
| Stream (0x01)      | Datagrams (`writeDatagram` / `datagrams.readable`)   | One datagram = one Telesthete packet. Boundaries preserved; **no** length prefix. |
| Channel (0x02)     | One bidirectional QUIC stream per `channel_id`        | Byte stream — **length-prefix each packet** (see below). |
| Control (0x00)     | A single dedicated reliable bidi stream              | Length-prefixed, same as Channel. |
| Board/Drop/Addressed/unknown | The dedicated reliable stream (hub default) | Length-prefixed. Addressed frames usually carry §6.6 chunks of large messages, which datagram loss would make un-reassemblable. |

**Length prefix on reliable carriers (foot-gun).** QUIC streams are
byte streams, not message streams: unlike UDP, AF_UNIX `SEQPACKET`, WS
binary frames, or QUIC *datagrams*, they do **not** preserve packet
boundaries. On any WebTransport reliable stream, every Telesthete
packet MUST be preceded by a 2-byte big-endian length
(`WT_STREAM_LEN_PREFIX = 2`) giving the byte count of the frame that
follows. The reader loops: read 2 bytes, read that many, parse one
frame, repeat. Datagrams need none of this.

**Datagram size.** QUIC datagrams are path-MTU bound and typically
smaller than Ethernet UDP — budget `MAX_DATAGRAM_SIZE = 1200` bytes for
the whole Telesthete packet (27-byte header + tag + payload) unless the
session's reported `maxDatagramSize` is larger. Producers fragment via
`FRAGMENT_CONT` (§5.4.1) to fit, exactly as on UDP.

**Loss & ordering.** Datagrams are unreliable and unordered, matching
Stream semantics exactly: §5.2 watermark drop applies unchanged.
Because each Channel is its own QUIC stream, loss on one Channel — or on
the datagram flow — never blocks another. This is the specific defect
§9.3 cannot avoid.

**Congestion control.** QUIC supplies congestion control for the
reliable streams (Channels, Control) for free. The datagram flow
(Streams/video) is paced by QUIC but never retransmitted — so real-time
rate control is the application's job, via the `RATE_HINT` /
`KEYFRAME_REQ` loop (§4.9, §4.10). This split is deliberate: bulk
transfer rides QUIC's loop; latency-critical media rides ours.

Advertise reachability with the `webtransport` capability (§12.5). The
reference relay serves WebTransport; neither reference library has a client.

---

## 10. Telesthetium Hub (relay)

Self-hosted relay/signaling server. Peers connect outbound, identify by
`band_id`. Hub matches peers in the same Band and bridges traffic.
Hub sees only the cleartext header (`band_id`, `channel_type`, `channel_id`)
+ opaque ciphertext. Cannot decrypt.

The reference relay is `rust/telesthitium` (binary `telesthete-hub`); its
conformance inventory is `rust/telesthitium/CONFORMANCE.md`. A relay forwards
frames without saying which peer sent them: a peer reached through a relay sees
the other peers of the band at the relay's address. Peers that must tell each
other apart through a relay should use one band per pair (§3.6).

By default a frame is delivered to every *other* peer in the band (never
echoed to its sender). §10.1 lets a peer opt in to addressed delivery.

Connection modes:
- **LAN:** Direct UDP, no hub needed.
- **Tunnel:** Both peers connect to hub, traffic relayed.
- **Hybrid:** Try LAN first, fall back to hub, prefer direct.
- **Terminating:** the peer connects to a server that is itself the band's
  other member (§10.2). Nothing is relayed.

The hub is also the default HTTP/3 terminator for WebTransport (§9.6)
and the WSS terminator for the legacy WebSocket fallback (§9.3): a
browser peer reaches the band by connecting to the hub over UDP/443,
and the hub bridges it to UDP/AF_UNIX peers in the same band. Routing
is by `band_id` (plus §10.1 route ids); the hub still cannot decrypt.

### 10.1 Addressed routing (v1.2, optional)

Broadcast relay makes every peer receive — and decrypt, and reassemble —
all band traffic, including large replies meant for one peer. Addressed
routing lets the hub deliver such traffic only to its addressee, using
nothing but the cleartext header.

**Route ids.** A route id is a nonzero `uint16`. Peers SHOULD derive it from
a stable name so every party computes the same id without coordination:

```
digest   = SHA-256("telesthete-route-v1:" || utf8(name))
route_id = first nonzero big-endian uint16 word of digest   (1 if none)
```

(Python `telesthete.protocol.route.route_id_for`, Rust
`telesthete::route_id_for`; pinned by `tests/vectors.json` `route`.) Ids are
16-bit, so distinct names can collide; a collision only widens delivery to
every peer sharing the id. Receivers MUST still check that a message is
meant for them, exactly as under broadcast.

**Declaration.** A peer declares its route id by sending a Route (0x05)
frame with `channel_id = route_id` and an empty payload, sealed like any
other frame (AAD `[0x05, id_hi, id_lo]`; the minimal frame is 43 bytes).
A routing hub:

1. records `peer → route_id` (one id per peer; a later declaration replaces
   it; `channel_id = 0` withdraws it), and
2. does **not** relay or federate the Route frame.

The record is soft state, forgotten when the peer is evicted (idle TTL),
disconnects, or the hub restarts. Peers SHOULD re-declare periodically
(e.g. alongside every keepalive) and on reconnect. A declaration from a
source the hub does not yet consider *eligible* (a UDP source that has not
passed validation, §10) is recorded but has no effect until it becomes
eligible.

**Addressed frames (0x06).** Addressed traffic uses its own channel type,
Addressed, whose `channel_id` is the **destination** route id. It is an
unreliable datagram with an application-defined plaintext (no §6.1 Channel
header, no reliability). An application may carry one §6.6 chunk per
frame. A separate type is required because on every other type
`channel_id` already means something — a Channel *connection* id (§6;
Python `Band.channel(id)`, Rust `ChannelHub::open(peer, id)`), a stream,
board, or drop id — and routing on it would black-hole that traffic
whenever some peer's route id collided with it.

**Delivery.** For a frame from peer *S* in band *B*, a *declarer* of id *X*
is a peer in *B*, other than *S*, that is currently eligible and declared
*X*:

| Frame                                                        | Delivered to |
|--------------------------------------------------------------|--------------|
| Route (0x05)                                                 | nobody (recorded, §10.1 step 1) |
| Addressed (0x06), `channel_id = X ≠ 0`, *X* has a declarer   | the declarers of *X* |
| Addressed (0x06), `channel_id = 0`, or *X* has no declarer   | every eligible peer in *B* except *S* (broadcast) |
| any other `channel_type`, Channel (0x02) included            | every eligible peer in *B* except *S* (broadcast) |

Counting only eligible declarers means whatever narrows delivery also
receives it: a declaration can never route a frame to nobody. The sender
never counts, so if it is the only peer holding *X* the addressee must be a
peer that never declared, and the frame is broadcast. Frames arriving over a
federation link are addressed against the receiving hub's local
declarations; declarations never cross a link.

*NAT rebinding.* A peer whose NAT mapping changes appears to the hub as a new
UDP source; the old entry would keep its id until idle eviction (≤ the TTL,
15 s by default) and draw that id's frames to a dead mapping. A routing hub
SHOULD therefore, when an eligible UDP peer holds *X*, withdraw *X* from any
other UDP entry with the same IP address that holds *X* and has been silent
since the new entry first appeared (the reference hub does). Two live peers
behind one NAT keep sending, so they keep sharing an id. A hub that doesn't
do this still delivers correctly once the re-declaring peer's old entry
expires; until then the addressee misses its addressed frames.

**Sending addressed traffic.** A sender frames every chunk (every fragment,
§6.6) of a message meant for one peer as an Addressed frame with
`channel_id` = that peer's route id, and keeps genuinely broadcast traffic
(announces, open calls) on its usual type. Only address a peer known to
declare (e.g. it advertises its route id in an application announce): an
Addressed frame reaches a non-declaring peer only by broadcast fallback,
and only if that peer accepts the type at all (see Compatibility).
Addressed frames are sealed with the spec AAD `[0x06, id_hi, id_lo]`, so a
rewritten destination fails authentication; a deployment whose receivers
authenticate with empty AAD seals them with empty AAD
instead (Python `route.pack_addressed(..., associated_data=b"")`).

**Compatibility.** Addressed routing is opt-in and needs no capability bit.
"Old" below means receivers deployed before this addendum; the hub column is
a hub without §10.1, which relays every type
to every peer.

| Receiver | Route (0x05) relayed by an old hub | Addressed (0x06) frame |
|----------|------------------------------------|------------------------|
| Spec peer (Python `Band`, Rust `Band`) | dropped: no handler (§2) | dropped unless the application registers a handler |
| Application transport (Python, empty AAD) | dropped: decrypts with empty AAD, Route is sealed with spec AAD → auth failure | **accepted** when sealed with empty AAD: it ignores `channel_type` and reports `channel_id` as the peer tuple, which nothing reads |
| ESP32 firmware (empty AAD) | dropped: auth failure | **accepted** when sealed with empty AAD: it ignores `channel_type` and `channel_id`; only single-chunk (`total = 1`) messages, as for any frame |
| Application example ports (TypeScript, Rust) | dropped: `type != 0x02` | **dropped**: they accept only `channel_type == 0x02` |

- *Old peer ↔ routing hub.* A peer that never declares gets broadcast
  delivery of everything except Addressed frames for an id an eligible peer
  declared — which were never for it. Channel (0x02) traffic is never
  routed by id, so library Channels and application transports that send
  `channel_id = 0` see byte-for-byte the old behaviour.
- *Routing peer ↔ old hub.* The old hub relays Route frames to everyone
  (dropped as above) and broadcasts Addressed frames, so every receiver
  that accepts the type gets them — the addressee included — and there is
  just no bandwidth saving.
- *Receivers that don't accept 0x06* (the example ports, spec `Band`s
  without a handler) never receive addressed traffic on either hub.
  Senders must only address peers that declare, which implies they speak
  §10.1.

**Security.** Route ids and declarations ride the cleartext header and are
not authenticated *to the hub*, which holds no key. `band_id` is cleartext
in every frame, so **anyone who knows a band's `band_id` — any on-path
observer of that band's traffic — can send a Route frame into it from any
source address and cause targeted delivery denial against one peer**:

- *Withdraw or replace a victim's id* by forging a Route frame (id 0, or
  another id) with the victim's exact source address — or, via the NAT
  rebind rule, with any port on the victim's IP — that the hub accepts as
  that peer. The victim's addressed frames then fall back to broadcast
  (still delivered) or, if a peer that isn't the victim still holds the id,
  go only to it. The effect lasts until the victim's next re-declaration,
  so it is **bounded by the re-declaration interval**; sustaining it
  requires re-forging at least that often.
- *Squat an id* by declaring it from a source the attacker controls. While
  that source is unvalidated the declaration is inert. Once validated (it
  must receive band traffic to stay useful, so this is not anonymous), it
  merely joins the victim as a co-declarer — the collision case — and
  receives copies of the victim's addressed ciphertext, which it could
  already obtain by sitting in the band as a broadcast peer. It cannot take
  the id away from a victim that keeps declaring.

None of this affects confidentiality or integrity: payloads are AEAD-sealed
exactly as before and receivers authenticate exactly as before. It adds no
capability against anyone who could already forge or rewrite headers on
path (who could drop or redirect any frame). Mitigations: peers re-declare
on a short interval (for example with every keepalive); senders treat
addressed delivery as best-effort and keep application-level retries; the
hub ignores declarations from unvalidated sources and never lets a
declaration route a frame to nobody; and the payload's own addressing (the
receiver checks that a message is meant for it) is unchanged. What a hub or
observer newly learns is which peer a frame is addressed to, by an id
derived from a peer name: treat route ids as metadata on par with the
source address the hub already sees. Declarations are band-scoped, so one
band's declarations never affect another band.

### 10.2 Terminating endpoints (optional)

A *terminating endpoint* is a server that is a member of every band it serves.
It holds those bands' keys (§3.6), accepts frames over §9.1 UDP, §9.3
WebSocket or both, and answers them as a peer. It never forwards a frame to
anyone else. A client reaches it exactly as it reaches a relay, with the same
addresses, URLs, frames and handshake, and cannot tell the two apart. In a band
served this way the endpoint is normally the client's only other member.

A terminating endpoint:

1. chooses the key by `band_id` and drops frames for bands it holds no key for,
   without decrypting (§3.6). It sends nothing in answer to a frame that does
   not authenticate, so it needs no source validation of the kind a relay may
   apply;
2. is a peer in each band: §3, §4 and §6 apply to it as to any peer. It drops
   Route frames (§2); §10.1 does not apply to it;
3. answers on the path a peer's frames arrive on: over UDP from the local
   address and port the peer sent to, over WebSocket on the same connection;
4. MAY treat each band as having one remote peer, reachable over whichever path
   most recently carried a frame that the band accepted (authenticated, not a
   replay under §3.3, and not ignored under §4.3). Then a peer that reconnects,
   or whose NAT mapping changes, keeps its session and its Channels. Only such
   frames move the path;
5. over WebSocket, behaves as a §9.3 server;
6. detects a lost peer by §4.5, not by the state of a connection.

When a terminating endpoint restarts, its sessions and connections are lost and
its session epoch increases (§4.3). Peers that implement §4.11 and §6.7
recover: over WebSocket when they reconnect, over UDP when they declare the
endpoint lost, or sooner if the endpoint sends HELLO to addresses it remembers.

For a terminating endpoint a restart is the ordinary case, and the limit in
§3.3 applies in full. The restarted endpoint accepts a replay of any session
recorded before the restart, on any path. Under rule 4 the replay also takes
over the path. A peer that restarts likewise accepts a replay of what the
endpoint sent it. An application that acts on messages uses a fresh PSK for
each session, or carries its own freshness (§3.3).

A relay and a terminating endpoint may run side by side on one host, on
different ports or paths.

---

## 11. Application Protocol Layering

Telesthete is a transport primitive. Applications ride inside the `data`
field of Channel and Stream payloads.

```
┌──────────────────────────────────────────────┐
│ Application (KVM, GPU surface stream, …)     │
├──────────────────────────────────────────────┤
│ Telesthete Channel / Stream                  │
│ (reliability, ordering, priority)            │
├──────────────────────────────────────────────┤
│ Telesthete Framing + Crypto                  │
│ (27B header, ChaCha20-Poly1305/AES-GCM)      │
├──────────────────────────────────────────────┤
│ UDP / AF_UNIX / WebTransport / WebSocket     │
└──────────────────────────────────────────────┘
```

The transport row is interchangeable: the application and the
Channel/Stream layer above it are identical whether the bytes ride UDP,
an AF_UNIX `SEQPACKET` socket, WebTransport datagrams+streams, or a
WebSocket. A browser dashboard is a first-class peer — it speaks the
same frame over §9.6 WebTransport and decodes §5.4 codec Streams with
WebCodecs (§5.5). No gateway transcode, no second protocol.

### 11.1 Application protocols

An application defines its own messages and carries them in Telesthete
payloads. Requests, replies and anything else that must arrive belong on a
Channel (§6), one application message per Channel message (§6.6 keeps the
boundary). Real-time data that may be dropped belongs on Streams (§5).

---

## 12. Cross-Language Implementation Guide

The wire format is the spec. The Python package and the Rust crate are
both v1.2 reference implementations, pinned to each other by
`tests/vectors.json`. `rust/telesthitium` is the reference relay (§10).
Any language can implement a conformant peer.

### 12.1 Minimal Client Requirements

A minimal client needs:
1. Pack/unpack the 27-byte frame header
2. ChaCha20-Poly1305 (IETF) encrypt/decrypt — the mandatory baseline
   suite (libsodium, `@noble/ciphers`, Go x/crypto, etc.)
3. Derive band_id and key from PSK (SHA256 + HKDF, §3.1)
4. A mandatory HELLO announcing `ciphers: ["chacha20-poly1305"]` and its
   `capabilities` (§4.3, §12.5)
5. A transport (UDP on LAN; WebTransport or WebSocket otherwise)

That's it. No need to implement `aes256-gcm`, Channel reliability, Board
replication, or the full multiplexer. A client that speaks the baseline
cipher, the mandatory handshake, Streams, and Control is a first-class
peer.

### 12.2 Implementation Estimates

| Platform        | Transport          | Est. LOC | Notes                        |
|-----------------|--------------------|----------|------------------------------|
| Python (ref)    | UDP + AF_UNIX + asyncio | ≈ 4,300 | Full library               |
| Rust (ref v1.1) | UDP + AF_UNIX + tokio | ≈ 8,300 | Full library, dmabuf, fds  |
| Kotlin/Android  | OkHttp WebSocket   | ~500     | Stream + Control only        |
| ESP32/C         | UDP or WebSocket   | ≈ 1,100  | Link profile (§12.6)         |
| Browser/JS      | Native WebSocket   | ~200     | Stream + Control only        |
| Browser/JS      | WebTransport       | ~300     | Stream (datagrams) + Channel (streams) + Control; pairs with WebCodecs for video (§5.5) |

### 12.3 Byte Order

All multi-byte integers are **big-endian** (network byte order), with
one explicit exception: dmabuf descriptor `fourcc` (§5.4.2) is
little-endian to match DRM tooling.

### 12.4 Constants

```
HEADER_SIZE        = 27
NONCE_LEN          = 12      (v1.2; 4 zero bytes || 8-byte BE sequence)
AUTH_TAG_SIZE      = 16      (Poly1305 or GMAC; both suites)
MIN_PACKET_SIZE    = 43      (header + tag)
MAGIC_DISCOVERY    = 0x54454C45
PROTOCOL_VERSION   = 3       (single wire version; maps 1.0->1, 1.1->2, 1.2->3.
                             v1.2 is BREAKING vs 1.0/1.1: new AEAD suites,
                             12-byte nonce, mandatory capability + cipher negotiation.)
BASELINE_CIPHER    = "chacha20-poly1305"   (v1.2; mandatory AEAD, §3.2)
KEEPALIVE_INTERVAL = 5       (seconds)
PEER_TIMEOUT       = 15      (seconds, 3x keepalive; the default, §4.5)
DEFAULT_WINDOW     = 32      (packets)
DEFAULT_RTO        = 500     (milliseconds)
MAX_CHANNEL_DATA   = 1024    (bytes per Channel packet)
FRAG_HEADER_LEN    = 21      (v1.2; Channel fragmentation envelope, §6.6)
MAX_CHUNK_PAYLOAD  = 1003    (v1.2; MAX_CHANNEL_DATA - FRAG_HEADER_LEN)
MAX_FDS_PER_PACKET = 5       (v1.1; 4 planes + 1 fence)
LOCAL_PSK          = "telesthete-local"   (v1.1 sentinel for §3.4)
STREAM_HEADER_LEN  = 8       (v1.1 §5.4)
WEBTRANSPORT_ALPN  = "h3"    (v1.2 §9.6)
WEBTRANSPORT_PORT  = 443     (v1.2; QUIC/UDP)
WT_STREAM_LEN_PREFIX = 2     (v1.2; uint16 BE per-packet length on reliable WT streams)
MAX_DATAGRAM_SIZE  = 1200    (v1.2; conservative QUIC datagram payload budget)
CHANNEL_TYPE_ROUTE = 0x05    (v1.2 §10.1; hub route declaration)
CHANNEL_TYPE_ADDRESSED = 0x06 (v1.2 §10.1; datagram addressed by route id)
ROUTE_ID_DOMAIN    = "telesthete-route-v1:"   (v1.2 §10.1; route_id derivation)
```

v1.2 is a breaking wire revision: capability announce and cipher
negotiation are mandatory, so there is no v1.0/v1.1 fallback. The only
deployed consumer at the time was upgraded in lockstep. Feature compatibility
*within* v1.2 is handled per-peer by capabilities (§12.5), not by version
fallback.

### 12.5 Capability negotiation (foundational, v1.2)

Capability announce is **mandatory**. Every peer's `HELLO`/`HELLO_ACK`
(§4.3, §4.4) MUST carry a `capabilities` array and an ordered `ciphers`
list. This is the foundation for cipher (§3.5), transport, and feature
selection; a peer that omits them is non-conformant.

Defined `capabilities` strings:

| Capability   | Meaning                                                         |
|--------------|-----------------------------------------------------------------|
| `dmabuf-v1`  | Peer can produce and/or consume Stream packets with `DMABUF`.   |
| `af-unix`    | Peer reachable via AF_UNIX (§9.4).                              |
| `sync-file`  | Peer honors `WITH_FENCE`. Implies `dmabuf-v1`.                  |
| `reuse-v1`   | Peer honors `REUSE`. Implies `dmabuf-v1`.                       |
| `webtransport` | Peer reachable via WebTransport (§9.6).                       |
| `keyframe-req` | Producer honors `KEYFRAME_REQ` (§4.9).                       |
| `rate-hint`  | Producer honors `RATE_HINT` (§4.10).                            |
| `board-v1`   | Peer participates in Board replication (§7).                    |
| `drop-v1`    | Peer speaks Drop file distribution (§8).                        |

An absent capability = not supported: the sender MUST NOT use that
feature with the peer and falls back to the baseline the feature extends
(e.g. §5.1 Stream payload over UDP). Capability strings are
forward-extensible; unknown ones are ignored.

The `ciphers` list is the AEAD suites the peer supports (§3.2), ordered
by preference; it MUST include the baseline `chacha20-poly1305`.
Selection follows §3.5. Cipher is a separate ordered field, not a
capability string, because preference order is significant.

Codec selection (H.264 / HEVC / AV1) for §5.4 codec Streams is **not** a
capability — it is negotiated by the application via
`METACONTROL` (§4.7) or out of band, so the transport stays codec-
agnostic. `webtransport` advertises reachability only; a peer may speak
WebTransport and UDP simultaneously and the sender picks per §9.5-style
preference (direct UDP > WebTransport > WebSocket).

---

## 13. Compatibility Matrix

v1.2 is a clean breaking revision; v1.0/v1.1 peers do not interoperate
(different AEAD, different nonce, optional-vs-mandatory capabilities) and
were never deployed beyond development. Within v1.2, all feature
compatibility is by capability (§12.5), negotiated per peer — a feature
is used with a peer only if it advertises the matching capability/cipher.

| Feature                       | Required to use it with a peer    |
|-------------------------------|-----------------------------------|
| Baseline AEAD + frame parse   | always (mandatory)                |
| §5.1 Stream payload (UDP)     | always (mandatory baseline)       |
| `aes256-gcm` suite            | `aes256-gcm` in peer's `ciphers`  |
| §5.4 StreamHeader / `DMABUF`  | `dmabuf-v1`                       |
| `WITH_FENCE` / `REUSE`        | `sync-file` / `reuse-v1`          |
| AF_UNIX transport             | `af-unix`                        |
| WebTransport transport        | `webtransport`                   |
| `KEYFRAME_REQ` / `RATE_HINT`  | `keyframe-req` / `rate-hint`     |
| Board (§7) / Drop (§8)        | `board-v1` / `drop-v1`           |
| Hub addressed routing (§10.1) | none — opt-in by Route declaration + Addressed (0x06) frames; falls back to broadcast. Address only peers that declare (see §10.1 Compatibility). |
| Many keys on one endpoint (§3.6) | none — local to the endpoint; peers see ordinary bands |
| Reconnection (§4.11) | none — answering a repeated HELLO is already required |
| Channel lifecycle (§6.7) | none — local reactions; RST is the existing §6.2 flag |
| Terminating endpoint (§10.2) | none — clients reach it as they reach a relay; recovery after its restart needs §4.11 and §6.7 in the client |
| Receiver-restart note (§3.3) | none — it states a limit; nothing is sent differently |

Absent capability ⇒ the sender restricts itself to the baseline the
feature extends. Unknown capabilities/ciphers are ignored, so the set is
forward-extensible without a version bump.

---

## 14. Dependencies

Reference implementations:
- **Python** (`telesthete/`) — ChaCha20-Poly1305 IETF baseline via PyNaCl
  bindings (`crypto_aead_chacha20poly1305_ietf_*`) or `cryptography`;
  `aes256-gcm` optional via the same. Python 3.10+
- **Rust** (`rust/telesthete/`) — `chacha20poly1305` (use the
  `ChaCha20Poly1305` IETF type, not `XChaCha20Poly1305`), `aes-gcm`
  (optional), `hkdf`, `sha2`, `nix` (AF_UNIX + SCM_RIGHTS), `tokio`

Cross-language: the baseline needs ChaCha20-Poly1305 (IETF, RFC 8439),
in every libsodium binding, Go `x/crypto`, Node `crypto`,
`@noble/ciphers`, etc. `aes256-gcm` is optional.

---

## 15. Open questions (v1.1)

1. Should `fourcc` be BE or LE? DRM uses LE-as-bytes-of-ASCII; the
   rest of the wire is BE. Inconsistent but matches DRM tooling.
   Resolved as LE; called out in §5.4.2 and §12.3.
2. Is `REUSE` worth a flag? `fstat(fd).st_ino` caching catches it
   at zero wire cost. Kept; remove in v1.2 if profiling shows the
   dup+fstat is irrelevant.
3. Is `WITH_FENCE` mandatory for correctness, or do we mandate
   double-buffering and skip the sync_file? For wlroots-style
   compositors a fence-per-frame is normal; for direct render
   targets it may be skipped. Optional in v1.1.
4. `SOCK_SEQPACKET` vs `SOCK_DGRAM` — SEQPACKET is correct but less
   universally supported in async UDS APIs. Implementations may
   start with `SOCK_DGRAM` and switch later.
5. Multi-process security on the AF_UNIX socket: do we want
   `SO_PEERCRED` checks on connect? Likely yes for any
   "untrusted-producer" scenario; out of scope for v1.1 if
   everything runs as the same UID.
6. (v1.2) WebTransport endpoint topology: is the hub always the HTTP/3
   terminator, or do individual hosts terminate WebTransport directly?
   Hub-terminated is the default (one public cert, reuses §10 routing).
   Direct host-terminated WT needs the `serverCertificateHashes`
   short-lived-ECDSA dance per browser; deferred unless a use case
   demands hub-less browser access.
7. (v1.2) Should lossy video over WebTransport datagrams rely on QUIC
   pacing alone, or is the §4.10 RATE_HINT loop mandatory? Advisory in
   v1.2; revisit if real deployments show encoder overrun on congested
   paths.
8. (v1.2) WebTransport datagram MTU: fixed `MAX_DATAGRAM_SIZE = 1200`
   or probe the session's `maxDatagramSize` and grow? Start fixed and
   conservative; probing is a later optimization.

---

## 16. Changelog

| Version | Date       | Changes                                                                                                                                                                                                                |
|---------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.0     | 2026-04-07 | Initial spec from Python reference implementation.                                                                                                                                                                     |
| 1.1     | 2026-05-11 | Added §3.4 local crypto profile, §5.4 StreamHeader + dmabuf descriptor (capability-gated), §9.4 AF_UNIX transport, §9.5 send-loop priority across transports, §12.5 capability negotiation. `PROTOCOL_VERSION` → 2. Backwards-compatible: v1.0 peers continue to interoperate. |
| 1.2     | 2026-06-30 | **Breaking wire revision** (collapsed into 1.2 — pre-adoption, sole consumer upgraded in lockstep; no version spam). **Browser/edge:** §9.6 WebTransport (Stream→datagrams, Channel/Control→reliable QUIC streams, length-prefixed), §5.5 WebCodecs decode of §5.4 codec Streams, §4.9 `KEYFRAME_REQ` + §4.10 `RATE_HINT`, §9.3 TCP head-of-line caveat. **Crypto remediation:** AEAD is now a negotiated suite — ChaCha20-Poly1305 (IETF) mandatory baseline + AES-256-GCM optional (§3.2); 12-byte nonce (was 24); per-cipher key derivation (§3.1); real AEAD AAD (the pre-v1.2 Python reference wrongly used XSalsa20/`SecretBox` with AAD prepended — non-interoperable with the spec/Rust). **Capability announce is now foundational/mandatory** with an ordered `ciphers` list and end-to-end cipher negotiation (§3.5, §4.3, §12.5). Replay protection §3.3 SHOULD→MUST. An application's Channel fragmentation envelope promoted to §6.6. **§6 Channel:** inner per-channel `seq` field added to §6.1 — the outer packet sequence is the AEAD nonce from the one shared per-session `SequenceSource` (§3.3) and is not contiguous per channel; reliability (acks, ordering, retransmits, dedup) tracks the inner `seq`, and retransmissions re-encrypt under a fresh outer sequence. **§7 Board / §8 Drop** specified (were "Future"): Board is a last-writer-wins replicated map with Lamport-clock timestamps and digest-driven anti-entropy; Drop is receiver-driven chunked, resumable file distribution; capabilities `board-v1`/`drop-v1`. Version fields reconciled to one `PROTOCOL_VERSION` (= 3; 1.0→1, 1.1→2, 1.2→3). |
| 1.2 (addendum) | 2026-10-12 | **Additive, wire-compatible; `PROTOCOL_VERSION` stays 3.** §10.1 optional hub addressed routing: new channel types Route (0x05), which declares a peer's 16-bit route id (`route_id = first nonzero BE u16 of SHA-256("telesthete-route-v1:" ‖ name)`), and Addressed (0x06), an application datagram whose `channel_id` is the destination route id. A routing hub consumes Route and delivers Addressed frames only to the eligible peers that declared the id, broadcasting everything else — Channel (0x02) included — as before. §10.1 documents the receiver compatibility matrix and the targeted-denial exposure of unauthenticated declarations. §6.6 reassembly hardening guidance (per-chunk cap, declared-`total` cap, optional byte budget, evicted-id memory). |
| 1.2 (addendum) | 2027-01-01 | **Additive, wire-compatible; `PROTOCOL_VERSION` stays 3.** §4.5: `PEER_TIMEOUT` is a default the application may change, on its own side only. §9.3: a WebSocket client may replace a silent connection. §6.4, §6.7 (g): with a changed `PEER_TIMEOUT`, retransmissions back off and go on for at least that long. |
