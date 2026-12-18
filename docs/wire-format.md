# Wire Format Specification

Canonical byte-level reference for every signed binary envelope produced by
the `identity` crate (`crates/identity/src/wire.rs` in Wavvon-server). This spec
spans three feature areas: multi-device identity (SubkeyCert, Pairing*,
RevocationEntry, HomeHubList, DeviceKeyRecord, DeviceKeyRetirement, DeviceIdlePolicy), E2E encrypted
DMs and voice keys (the v3 DM envelope, the device-keyed voice wrap), and identity verification
(PublicHubProfile, SignedPrefsBlob).

Client implementations **must** reproduce these exact byte sequences to
interoperate. The vectors are data, in `crates/identity/wire-vectors.json` in
Wavvon-server; `crates/identity/tests/wire_vectors.rs` there only loads that file
and asserts the crate reproduces it, and every other implementation asserts
the same file. The hex below is copied from it — the spec and the code must
stay in sync.

For the higher-level design rationale behind these envelopes see
[multi-device.md](multi-device.md) and [e2e-encryption.md](e2e-encryption.md).

---

## Primitive encoding helpers

All multi-byte integers are **little-endian**.

| Helper | Encoding |
|--------|----------|
| `write_u32_le(v)` | 4 bytes, LE |
| `write_u64_le(v)` | 8 bytes, LE |
| `write_str(s)` | `write_u32_le(len(s))` + UTF-8 bytes of `s` |
| `write_str_vec(v)` | `write_u32_le(len(v))` + each element as `write_str` |

---

## Fixed inputs for test vectors

```
master seed : 01 02 03 … 20  (bytes 1–32)
subkey seed : 21 22 23 … 40  (bytes 33–64)
timestamp   : 1_700_000_000  (0x65_53_F1_00, u64 LE = 00 f1 53 65 00 00 00 00)
```

Derived public keys (Ed25519, encoded as hex):

```
master_pub : 79b5562e8fe654f94078b112e8a98ba7901f853ae695bed7e0e3910bad049664
subkey_pub : e7f162a10bec559afea195e4dce84b69568d5d2cb0963eb446c0685e2b17f2f0
```

Device keys are random, never derived, so the vectors carry them as fixtures
(`device_scalar_a/b`, `device_pub_a/b`, `device_id_a/b/c`, `history_key`,
`dm_message_key`, `dm_body_nonce`, `history_bundle` in `wire-vectors.json`).
A `device_id` is 16 random bytes written as 32 lowercase hex characters.

---

## Envelope layouts

### HomeHubList

Signed by the master key. Fields used for signature:

```
prefix       : "wavvon/home-hub-list/v1\0"   (24 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
hubs         : write_str_vec(hubs)
issued_at    : write_u64_le(issued_at)
sequence     : write_u64_le(sequence)
```

**Test vector** — hubs = `["https://hub.example"]`, sequence = 1:

```
signing_bytes:
  776176766f6e2f686f6d652d6875622d6c6973742f7631004000000037396235
  3536326538666536353466393430373862313132653861393862613739303166
  3835336165363935626564376530653339313062616430343936363401000000
  1300000068747470733a2f2f6875622e6578616d706c6500f153650000000001
  00000000000000

signature (master):
  193d446382d6dde14c0d85cf3b92a13858c7daa702bf284688af0514019de566
  5dbe52be683d41f85fa004c2b0c8be329ac608dbb18a4c03e9e0fd4380db0907
```

---

### SubkeyCert

Signed by the master key. Fields used for signature:

```
prefix       : "wavvon/subkey-cert/v1\0"   (22 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
subkey_pubkey: write_str(subkey_pubkey_hex)
device_label : write_str(device_label)
issued_at    : write_u64_le(issued_at)
not_after    : 0x00  if None
               0x01 + write_u64_le(t)  if Some(t)
fallback_hubs: write_str_vec(fallback_hubs)
```

**Test vector** — device_label = `"laptop"`, not_after = None, fallback_hubs = `[]`:

```
signing_bytes:
  776176766f6e2f7375626b65792d636572742f76310040000000373962353536
  3265386665363534663934303738623131326538613938626137393031663835
  3361653639356265643765306533393130626164303439363634400000006537
  6631363261313062656335353961666561313935653464636538346236393536
  3864356432636230393633656234343663303638356532623137663266300600
  00006c6170746f7000f15365000000000000000000

signature (master):
  ba99a98b72bef53d3dfc4767728806ca27cd247ecc11383453696d0011fc586e
  9eaf583c9632ff2805358dfda0de59f0cc8ca9aad33a5877be0d680b40513209
```

---

### RevocationEntry

Signed by the master key. Fields used for signature:

```
prefix       : "wavvon/revocation/v1\0"   (21 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
subkey_pubkey: write_str(subkey_pubkey_hex)
revoked_at   : write_u64_le(revoked_at)
```

**Test vector** — revoked_at = `TS + 500 = 1_700_000_500`:

```
signing_bytes:
  776176766f6e2f7265766f636174696f6e2f7631004000000037396235353632
  6538666536353466393430373862313132653861393862613739303166383533
  6165363935626564376530653339313062616430343936363440000000653766
  3136326131306265633535396166656131393565346463653834623639353638
  6435643263623039363365623434366330363835653262313766326630f4f253
  6500000000

signature (master):
  6020787fb48d42085cbc7dbd8b3c78c7a4d1bcaa390baf2a9248af5d1d4b2408
  13e2775acb86820f4ec106ae3b36df01a65c1db784fc40b36f279af50e0d910d
```

---

### SignedPrefsBlob

Signed by the master key. Fields used for signature:

```
prefix       : "wavvon/prefs-blob/v1\0"   (21 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
blob_version : write_u64_le(blob_version)
sha256_digest: SHA-256(ciphertext_bytes)   (32 bytes, raw)
```

Note: `ciphertext_hex` in the JSON is the hex of the raw ciphertext. The
hash is computed over the raw bytes, not the hex string.

**Test vector** — blob_version = 1, ciphertext = `"ciphertext"` (UTF-8):

```
ciphertext_hex : 63697068657274657874
signing_bytes:
  776176766f6e2f70726566732d626c6f622f7631004000000037396235353632
  6538666536353466393430373862313132653861393862613739303166383533
  6165363935626564376530653339313062616430343936363401000000000000
  00305531dcc50ebca31cf1d5b31e9fc76ed51f66b3b6dd5a030c6539ae6532f9
  79

signature (master):
  7c463797b5cc76b3d8f47e6f86eff82bdbb8797bb538efcecfb8f743aed0c621
  d71d62612bd7aa750745710f0b3796ac60c8b4aefaeeb0f98883c5f47c8a1b0c
```

---

### PairingOffer

Signed by the master key. Fields used for signature:

```
prefix        : "wavvon/pairing-offer/v1\0"   (24 bytes incl. NUL)
master_pubkey : write_str(master_pubkey_hex)
home_hubs     : write_str_vec(home_hubs)
pairing_token : write_str(pairing_token)
issued_at     : write_u64_le(issued_at)
expires_at    : write_u64_le(expires_at)
```

**Test vector** — home_hubs = `["https://hub.example"]`, token = `"tok123"`,
expires_at = `TS + 300`:

```
signing_bytes:
  776176766f6e2f70616972696e672d6f666665722f7631004000000037396235
  3536326538666536353466393430373862313132653861393862613739303166
  3835336165363935626564376530653339313062616430343936363401000000
  1300000068747470733a2f2f6875622e6578616d706c6506000000746f6b3132
  3300f15365000000002cf2536500000000

signature (master):
  93add8ced681c4dda4060417ba2f7301bff6a64876d015c30fa976307edeec75
  b69ff0af42a9415a50ce605ef2c561a70d19de0820334c16054336f904ec540f
```

---

### PairingClaim

Signed by the **subkey** (new device), not the master. Fields used for signature:

```
prefix        : "wavvon/pairing-claim/v1\0"   (25 bytes incl. NUL)
pairing_token : write_str(pairing_token)
subkey_pubkey : write_str(subkey_pubkey_hex)
device_label  : write_str(device_label)
```

**Test vector** — token = `"tok123"`, device_label = `"laptop"`:

```
signing_bytes:
  776176766f6e2f70616972696e672d636c61696d2f76310006000000746f6b31
  3233400000006537663136326131306265633535396166656131393565346463
  6538346236393536386435643263623039363365623434366330363835653262
  313766326630060000006c6170746f70

proof (subkey signature):
  cea1002c8bcad922848865158e5e7b2a7241929fcb13ce4a288e52cfecf912b7
  1e2527ee0929198c2450027fb06ae04ac5f82acfffca28494feca7d253e22709
```

---

### PairingComplete

Not directly signed; it is a container that wraps a `SubkeyCert` (see above),
the ECIES-wrapped prefs key `wrapped_blob_key_hex`, and, when the enrolling
device sends its history, `wrapped_history_key_hex` (the key of the history
bundle, wrapped the same way) and `history_sha256` (lowercase hex SHA-256 of
the uploaded bundle ciphertext). Both history fields are optional. No separate
signing bytes. The new device's DM key is not part of pairing: it generates its
own and publishes a `DeviceKeyRecord`.

**ECIES wrap** (Wavvon-server: `crates/identity/src/ecies.rs`), for a
32-byte secret and a recipient's Ed25519 public key:

```
recipient_x : Ed25519 pubkey → Montgomery form (X25519 pubkey)
eph         : fresh X25519 keypair (eph_secret, eph_pub)
shared      : X25519(eph_secret, recipient_x)
key         : HKDF-SHA256(ikm = shared, salt = eph_pub, info = "wavvon/ecies/v1") → 32 bytes
ct          : AES-256-GCM(key, nonce[12], secret), no associated data → 48 bytes incl. tag
output      : eph_pub[32] || nonce[12] || ct[48]   (92 bytes, sent as 184 hex chars)
```

The recipient derives its X25519 scalar from its own Ed25519 seed (SHA-512 of
the seed, first 32 bytes, clamped) and reverses the steps.

**Test vector** — secret = `d0 d1 … ef`, recipient = `subkey_pub`,
eph_secret = `a0 a1 … bf`, nonce = `c0 c1 … cb` (fixed only for the vector;
both are random in use):

```
wrapped:
  605a725d2a4adfeeb1a29e17edd621c1b7593ee8cdbc44ac6c4ab6e2f805d23c
  c0c1c2c3c4c5c6c7c8c9cacbb1f9260522804ce8d1b77c71b46ef23908cafcc0
  db96d1ff899645f59f4863208ad6b0be8d3ea8204a2cf79cea36655a
```

---

### DeviceKeyRecord

A device's own DM and voice key. Signed by the device's subkey; the master's
`SubkeyCert` for that subkey (`signer_cert`) travels beside it and is not part
of the signing bytes. A verifier checks the cert (master to subkey), that
`signer_pubkey` is the cert's subkey, and the signature.

```
prefix       : "wavvon/device-dh-key/v1\0"   (24 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
device_id    : write_str(device_id)
signer_pubkey: write_str(subkey_pubkey_hex)
dh_pubkey_hex: write_str(x25519_pubkey_hex)
label        : write_str(label)
issued_at    : write_u64_le(issued_at)
```

The X25519 key never changes for a `device_id`; a new key is a new device.

**Test vector** — vector `device_dh_key`: master = `master_pub`, signer =
`subkey_pub`, device_id = `device_id_a`, dh_pubkey = `device_pub_a`, label
`"laptop"`, issued_at 1700000100:

```
signing_bytes:
  776176766f6e2f6465766963652d64682d6b65792f763100400000003739623535363265386665363534663934303738623131326538613938626137393031663835336165363935626564376530653339313062616430343936363420000000303031313232333334343535363637373838393961616262636364646565666640000000653766313632613130626563353539616665613139356534646365383462363935363864356432636230393633656234343663303638356532623137663266304000000064383965336261643739343337646265643966383433343138333034663436306666303563376665383166653461393537376138303463623933363766663636060000006c6170746f7064f1536500000000

signature (subkey):
  c2500e761c560cf6dbfc27e732e8790d7663ab14f648c454d10f14b4096ee923
  40bd51f4ecbad6946b80933b5d1a014e4f846fec0a3af0fbb9a657d76c32ac0c
```

---

### DeviceKeyRetirement

Final: a retired `device_id` is never listed again, by any hub. Signed by the
master, or by the retiring device's own subkey (the verifier takes the
device's record to know which key that is).

```
prefix       : "wavvon/device-retire/v1\0"   (24 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
device_id    : write_str(device_id)
retired_at   : write_u64_le(retired_at)
```

**Test vector** — vector `device_retire`: device_id = `device_id_a`, retired_at
1700000200. `signature` is the master's, `signature_by_device` the subkey's:

```
signing_bytes:
  776176766f6e2f6465766963652d7265746972652f7631004000000037396235353632653866653635346639343037386231313265386139386261373930316638353361653639356265643765306533393130626164303439363634200000003030313132323333343435353636373738383939616162626363646465656666c8f1536500000000

signature (master):
  793190d6e1bb3ac5bb48bcaa38bde98f9a4888ef55460ae2c08646811cc71564
  393d60b2a1849b92f6da8eebaf48c2d5a2310c2920e917a534d3e01d9f18420b

signature_by_device (subkey):
  f90a48d21e5a734e51c6de16baf574fbaf4fe8cb443e5fe3c9a85e75be38217a
  c22c4ae1a81f6803c3178a4feb99ecb29081ffcfd802d8f0368f0f6dbd3ba800
```

---

### DeviceIdlePolicy

How long one device may go unused before its home hubs detach it (0 = never;
a device without a policy is "never"). The highest `sequence` wins. Signed by
the master or by the device's own subkey.

```
prefix       : "wavvon/device-idle/v1\0"   (22 bytes incl. NUL)
master_pubkey: write_str(master_pubkey_hex)
device_id    : write_str(device_id)
max_idle_days: write_u32_le(max_idle_days)
sequence     : write_u64_le(sequence)
issued_at    : write_u64_le(issued_at)
```

**Test vector** — vector `device_idle`: device_id = `device_id_a`, max_idle_days
90, sequence 3, issued_at 1700000300:

```
signing_bytes:
  776176766f6e2f6465766963652d69646c652f76310040000000373962353536326538666536353466393430373862313132653861393862613739303166383533616536393562656437653065333931306261643034393636342000000030303131323233333434353536363737383839396161626263636464656566665a00000003000000000000002cf2536500000000

signature (master):
  079291b57f923baf9a180769636a7a627a98a1c226a5c20fe34e45c31513c549
  fe5626cf5e5348e2c16acfe05488d960efef3d3a413b0b7a0035dc989f87a608

signature_by_device (subkey):
  74226c47f060b6fe46356eb6c8f1b48266745b996cfdac31a027f7bfa8751700
  6efaefcf95f7cba4f5ad2446a6140d522b8a5ee75670357f22681d60a888d50b
```

---

### DM envelope v3 (`dm-ciphertext/v3`)

The only 1:1 encrypted envelope. The body is sealed once under a random
message key K; K is wrapped once per device through a pairwise double ratchet
between the sending device's and the receiving device's DM keys. Signed by the
sending device's subkey (or by the canonical key when no `signer_cert` is
attached); the hub recomputes the bytes and verifies the signature.

```
prefix          : "wavvon/dm-ciphertext/v3\0"   (24 bytes incl. NUL)
conv_id         : write_str(conv_id)
message_id      : write_str(message_id)          (a fresh UUID chosen by the sender)
sender_device_id: write_str(sender_device_id)
body_nonce_hex  : write_str(body_nonce_hex)
body_ct_hex     : write_str(body_ct_hex)
slot_count      : write_u32_le(len(slots))
each slot, sorted by device_id (byte order of the hex string):
  device_id     : write_str(device_id)
  dh_pubkey_hex : write_str(ratchet_dh_pubkey_hex)
  message_index : write_u32_le(message_index)
  prev_count    : write_u32_le(prev_count)
  key_ct_hex    : write_str(key_ct_hex)
```

The hex fields are length-prefixed **hex strings**, not raw bytes. The body is
`AES-256-GCM(K, body_nonce[12], plaintext)` with associated data `conv_id` then
`message_id` (UTF-8, plain concatenation). A slot's `key_ct` is
`AES-256-GCM(mk, derive_nonce(mk), K)` (48 bytes) with `mk` the ratchet message
key of that pair session. The sender omits its own device: its own record of
the message is the plaintext it kept. A device the sender blocked (a known
`device_id` whose key changed) gets no slot either; the send request names it
in `left_out_devices`, beside the envelope and outside the signed bytes, so
this layout does not change ([sdk-dm.md](sdk-dm.md) §2).

**Test vector** — vector `dm_envelope_v3` (two slots, listed unsorted on
purpose, sender `device_id_c`): its `signing_bytes`, `signature`,
`body_ciphertext` and `slot_key_ciphertexts` are in `wire-vectors.json`; the
pairwise ratchet behind a slot is vector `dr_session_v3`.

---

### Voice sender-key wrap (voice-transport-v2)

Not a signed envelope — an AEAD construction (sender authenticity comes
from the device-device X25519 DH; only the claimed sender device's key can
derive the wrap key). Both keys are **device DM keys**, taken from the
`DeviceKeyRecord` that came with the roster. Canonical impl:
`crates/identity/src/voice.rs` (Wavvon-server); design in
[voice-transport-v2.md](voice-transport-v2.md).

```
shared    : X25519(sender_device_scalar, recipient_device_x25519_pub)
wrap_key  : HKDF-SHA256(ikm=shared, salt=channel_id UTF-8,
                        info="wavvon/voice-key/v2")      (NO NUL — HKDF info)
plaintext : sender_key[32] || nonce_salt[4] || key_id_be[4]   (40 bytes)
ciphertext: AES-256-GCM(wrap_key, nonce[12], plaintext)  (+16-byte tag)
```

**Test vector** — vector `voice_key_wrap_v2`: sender device scalar
`device_scalar_a`, recipient device scalar `device_scalar_b`, channel_id
`"chan-vector-2"`, sender_key `c1..e0`, nonce_salt `aabbccdd`, key_id 99, wrap
nonce `0102030405060708090a0b0c`:

```
ciphertext:
  273e6d1e83933ccb3ea2f2bd34bf8256d3d71f77d4eaff37925e69f9d93a79b8
  ee2a29f84f112683ca594109d83ee02bac09b8dc86de5ecd
```

### Voice packet seal (voice-transport-v2)

```
header    : key_id_be[4] || ctr_be[8] || ts_be[4]        (16 bytes, cleartext)
nonce     : nonce_salt[4] || ctr_be[8]                   (12 bytes)
packet    : header || AES-256-GCM(sender_key, nonce, aad=header, opus)
```

`ctr` is a per-sender-key monotonic u64; never reused under one key.
The relay prepends `sender_id_be[2] || packet_type[1]` on the downlink
and never reads past the header.

**Test vectors** — sender_key `c1..e0`, nonce_salt `aabbccdd`,
key_id 99, payload UTF-8 `"opus-frame-vector"`:

```
ctr=0, ts=1000:
  000000630000000000000000000003e832dbc83526f73e83a90b59aaab331078
  f359b00fcfab1fa0e6c514ea2034da79b2
ctr=7, ts=5000:
  0000006300000000000000070000138823adf6d5a771baa49d8de5ed1c99e5d5
  f12e9fffa9ba4fb471ca80882171360024
```

### E2E DM encryption (dr_session_v3, history_wrap)

Not signed envelopes: the key derivations and AEAD behind the DM envelope
above. Canonical impl: `crates/identity/src/dm.rs` (Wavvon-server); scheme in
[e2e-encryption.md](e2e-encryption.md), what a program implements in
[sdk-dm.md](sdk-dm.md). Every ciphertext is AES-256-GCM, tag appended; every
HKDF is SHA-256 and no info string carries a NUL. The static keys are the
**device DM keys** (random X25519 scalars), never an identity's Ed25519 seed.

```
dr_session_v3  rk0   = HKDF(X25519(own device, peer device pub), salt=conv_id, info="wavvon/dr-init/v3")
               KDF_RK(rk, dh) = HKDF(ikm=dh, salt=rk, info="wavvon/dr-rk/v2", 64) -> (rk', ck)
               KDF_CK(ck)     = HKDF(ikm=ck, no salt, info="wavvon/dr-ck-step/v2", 64) -> (mk, ck')
               nonce          = HKDF(ikm=mk, no salt, info="wavvon/dr-nonce/v2", 12)
```

The initiator's first sending chain is `KDF_RK(rk0, X25519(eph, their device pub))`;
the responder derives the same chain from the first slot's `dh_pubkey_hex`,
then seeds its own sending chain with a fresh ratchet key. Only the init info
changed from the version 2 ratchet; the other infos keep their `/v2` spelling.
The vector `dr_session_v3` carries the fixed inputs and every intermediate
key and ciphertext (`rk0` through `reply_step_ckr`: message 0, the reply, and
the initiator's DH-ratchet step on it).

**History at pairing** — vector `history_wrap`: the confirming device wraps the
history key H for the claiming subkey exactly like `wrapped_blob_key_hex`
(`wrapped_history_key_hex`) and publishes `history_sha256`, the lowercase hex
SHA-256 of the uploaded ciphertext bundle. The bundle's plaintext layout is the
SDKs' business (sdk-dm.md); the hub only holds the opaque ciphertext.

---

### PublicHubProfile

```
prefix      : "wavvon/public-hub-profile/v1\0"   (29 bytes incl. NUL)
pubkey      : write_str(pubkey_hex)
issued_at   : write_u64_le(issued_at)
hub_count   : write_u32_le(len(public_hubs))
per hub     : write_str(hub_url)
              write_str(hub_name)
              write_u64_le(joined_at)
```

Signed by the user's Ed25519 identity key. `display_name` and `avatar` travel
with the profile but are not signed.

**Test vector** — pubkey = `master_pub`, issued_at = timestamp, hubs =
(`https://hub.example`, `Example Hub`, 1_690_000_000) and
(`https://other.example`, `Other`, 1_695_000_000):

```
signing_bytes:
  776176766f6e2f7075626c69632d6875622d70726f66696c652f763100400000
  0037396235353632653866653635346639343037386231313265386139386261
  3739303166383533616536393562656437653065333931306261643034393636
  3400f1536500000000020000001300000068747470733a2f2f6875622e657861
  6d706c650b0000004578616d706c6520487562805abb64000000001500000068
  747470733a2f2f6f746865722e6578616d706c65050000004f74686572c0a507
  6500000000

signature (master):
  9f7ea02f84a3590bb2f9d670aafa0c245c607624b1d6328069d337fc881ae700
  2ac4190b55da6031e8f137b979b15ea5a351009ae9cf11509723f36c431cf104
```

---

### Auth challenge answer (`tagged-v2`, bound to the server)

```
prefix      : "wavvon/auth-challenge/v2\0"   (25 bytes incl. NUL)
server key  : u32 LE length, then the server's public key as lowercase hex
challenge   : the 32 challenge bytes, raw (no length prefix)
```

What a hub or farm naming `"scheme": "tagged-v2"` in its `POST /auth/challenge`
response accepts, and the only answer a current one accepts. The server key is
the one the **client** already holds for the server it means to sign in to (a
saved hub's id, the key that hub's `/info` presented, a farm's `/farm/info`),
never anything the challenge response supplies. The v1 answer below named no
server, so a hostile hub could pass another server's challenge through, collect
the answer and sign in there as the user (Wavvon-server#294); a v2 answer
relayed that way names the relaying hub and fails. A hub offering v2 refuses v1
answers outright, since a relaying hub could otherwise downgrade the scheme it
shows the client.

Vector `bound_auth_challenge` in Wavvon-server:
`crates/identity/wire-vectors.json` (server key: the `new_pub` fixture,
challenge `0x00 … 0x1f`, master seed).

### Auth challenge answer (`tagged-v1`, superseded)

Still answered by clients to a server that only names `tagged-v1` (an older
hub); no current hub or farm accepts it.

```
prefix      : "wavvon/auth-challenge/v1\0"   (25 bytes incl. NUL)
challenge   : the 32 challenge bytes, raw (no length prefix)
```

Signed by the key named in `POST /auth/verify`. A hub or farm that accepts this
answers `POST /auth/challenge` with `"scheme": "tagged-v1"`, and it is the only
answer a server accepts or a client gives: a client refuses a server that names
no scheme. The raw answer (a signature over the bare challenge) was removed
before 1.0, since signing bytes a server chose is what the tag exists to stop
(Wavvon-server#111, #197). A client also refuses a challenge that is not
exactly 32 bytes, the length a Wavvon server issues.

Vector (challenge `0x00 … 0x1f`, master seed `0x01 … 0x20`):

```
signing bytes:
  776176766f6e2f617574682d6368616c6c656e67652f763100000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
signature:
  8a9cb870c40c8f1a4b88e7c8eb4a67bfae8115c98516e62d7bc383f421259cd452915257d6f7030af1e50249b3a08e820f482d1831f3a12a53524bffcd925f04
```

---

### Federated plaintext DM (v2)

```
prefix          : "wavvon/federated-dm/v2\0"   (23 bytes incl. NUL)
conversation_id : write_str(conversation_id)
conv_type       : write_str(conv_type)
content         : write_str(content)
message_id      : write_str(message_id)        a UUID the sender's client chose
created_at      : u64 LE, unix seconds         the time the client signed
members         : u32 LE count, then write_str(member) for each,
                  sorted lexicographically, duplicates removed
```

What a client signs when the hub advertises `dms.plaintext.v2`, sending
`message_id` and `created_at` beside `plaintext_signature`; the hub adopts
both (`created_at` within five minutes of its own clock) and verifies against
the conversation's current members, so a client signs the member set as it
stands at send time. A receiving hub verifies against the members the
delivery names, refuses a message more than 30 days old or five minutes in the
future, and ignores a message id it already holds, so v1's replay and
re-membering (Wavvon-server#311) are closed. Vector
`federated_plaintext_dm_v2` in Wavvon-server:
`crates/identity/wire-vectors.json`.

### Federated plaintext DM (v1, superseded)

Signed by clients for a hub without `dms.plaintext.v2`; an upgraded hub
refuses it.

```
prefix          : "wavvon/federated-dm/v1\0"   (23 bytes incl. NUL)
conversation_id : write_str(conversation_id)
conv_type       : write_str(conv_type)
content         : write_str(content)
```

Signed by the sender's identity key and sent as `plaintext_signature` with a
DM in the clear; a receiving hub refuses a plaintext federated DM without it.
A device signing with a key other than the canonical one (a paired subkey, or
a self-certified device the hub seated as its master) also sends
`plaintext_signer_cert`, the master-signed cert tying that key to the sender —
verified the same way as `signer_cert` on an encrypted envelope. Clients send
it only to a hub advertising `dms.plaintext.signercert`; an older hub checks
the signature against the canonical key alone and refuses the send.
Vector (`"conv-1"`, `"dm"`, `"héllo"`, master seed `0x01 … 0x20`):

```
signing bytes:
  776176766f6e2f6665646572617465642d646d2f76310006000000636f6e762d3102000000646d0600000068c3a96c6c6f
signature:
  19cb16f7d84ee382ee5d2b01ac60e340b6011fe912a733f10b53785ce555e5844e4a49eab1f44fd5543c4a0d5b3a5efdc227bb02ced6c72705c9de15f5e49a0a
```

### Alliance voice grant

```
prefix  : "wavvon/alliance-voice-grant/v1\0"   (31 bytes incl. NUL)
payload : serde_json::to_string(&AllianceVoiceGrantPayload), raw bytes
```

Signed by the origin hub's key, verified by the owning hub; no client
computes it, which is why the payload is JSON rather than an identity-crate
encoding (see [alliances.md](alliances.md)). The payload may carry
`alliance_role_ids`: the alliance roles the subject holds on the origin hub,
omitted when empty so a grant stating none is byte-for-byte the one minted
before roles existed. A client carries the grant through as opaque JSON and
never re-serialises it, so no client mirror changes. Untagged grants from older hubs
are still accepted until a major. Vector (payload `{"alliance_id":"a-1"}`,
master seed `0x01 … 0x20`):

```
signing bytes:
  776176766f6e2f616c6c69616e63652d766f6963652d6772616e742f7631007b22616c6c69616e63655f6964223a22612d31227d
signature:
  b609cb64511dcf807542e6b05c959053d97852757753c486bbcaee73a0acbfe82a063e1f84851802b8200b4b2920e7c39cfe49533f002245aad0a68df5e1e904
```

### Webhook delivery (`X-Wavvon-Signature-V1`)

```
prefix    : "wavvon/webhook-delivery/v1\0"   (27 bytes incl. NUL)
timestamp : u64 LE   (the X-Wavvon-Timestamp value)
body      : the request body, raw bytes, unprefixed
```

What a hub signs over a POST to a program: Ed25519 by the hub key for a slash
or component dispatch, HMAC-SHA256 by the webhook's signing key for an outgoing
webhook and for the moderation check (whose raw secret is the UTF-8 bytes of
the one the operator typed). Sent as `X-Wavvon-Signature-V1` (the body-only `X-Wavvon-Signature` was
removed before 1.0). Advertised as
`webhooks.signedtimestamp`. Vectors (`1_700_000_000`):

```
signing bytes (body {"type":"slash_command"}):
  776176766f6e2f776562686f6f6b2d64656c69766572792f76310000f15365000000007b2274797065223a22736c6173685f636f6d6d616e64227d
Ed25519 signature, master seed 0x01 … 0x20:
  86328471c43aa165ef1ed671d51e46eaeb8de46d6921c51f7bfe9541825b0e246c90acd6b4aa1b977e4cde24271abcd762ff1c7871436de6ab7e1bea627f3c01

HMAC, secret = 32 × 0x07:
  signing key = HKDF-SHA256(secret, salt "wavvon-webhook-signing", info ""):
    351763f9898ddacf3bb67a23c046e219c03c85e5097a965a35f940bc8ae93c87
  HMAC over the signing bytes for body {"type":"hub_event"}:
    42abcf09c2fbd629a8ba1bff16e7f315b27ad167fb36a2f68e648716ee3079d3
```

Both are in Wavvon-server: `crates/identity/wire-vectors.json` as
`webhook_delivery_hub` and `webhook_delivery_outgoing`, with the header names.
That file is the one authority for every
vector in this document and ships as an asset of each server release; a string
starting with `@` in it names an entry of its `fixtures`.

---

## Version bump policy

The version tag is part of the signing bytes. Any change to the field layout
**must** use a new tag (e.g. `wavvon/subkey-cert/v2\0`) so old verifiers
reject the new format cleanly. Add the new version's vectors to
`identity/wire-vectors.json` in Wavvon-server, next to the old ones.
