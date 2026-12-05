# Wire Format Specification

Canonical byte-level reference for every signed binary envelope produced by
the `identity` crate (`crates/identity/src/wire.rs` in Wavvon-server). This spec
spans three feature areas: multi-device identity (SubkeyCert, Pairing*,
RevocationEntry, HomeHubList), E2E encrypted DMs (EncryptedDmEnvelope,
GroupEncryptedEnvelope, group key distribution), and identity verification
(DhKeyRecord, PublicHubProfile, SignedPrefsBlob).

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

Derived X25519 DH public key (standard ed25519→x25519 conversion:
`SHA-512(master seed)[0..32]` → clamp → `X25519(scalar, basepoint)`):

```
master_dh_pub : 4a3807d064d077181cc070989e76891d20dca5559548dc2c77c1a50273882b38
```

Fixed inputs shared by the DM-envelope vectors below:

```
conv_id        : "conv123"
ciphertext_hex : 63697068657274657874   (hex of "ciphertext")
nonce_hex      : 0102030405060708090a0b0c
```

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

Not directly signed; it is a container that wraps a `SubkeyCert` (see above)
and two ECIES-wrapped secrets, `wrapped_blob_key_hex` and
`wrapped_dh_seed_hex`. No separate signing bytes.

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

The recipient derives its X25519 scalar from its own Ed25519 seed (the
standard conversion above) and reverses the steps.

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

### DhKeyRecord

```
prefix       : "wavvon/dh-key/v1\0"   (18 bytes incl. NUL)
pubkey       : write_str(ed25519_pubkey_hex)
dh_pubkey_hex: write_str(x25519_pubkey_hex)
```

Signed by the user's Ed25519 identity key.

**Test vector** — pubkey = `master_pub`, dh_pubkey = `master_dh_pub`:

```
signing_bytes:
  776176766f6e2f64682d6b65792f763100400000003739623535363265386665
  3635346639343037386231313265386139386261373930316638353361653639
  3562656437653065333931306261643034393636344000000034613338303764
  3036346430373731383163633037303938396537363839316432306463613535
  35393534386463326337376331613530323733383832623338

signature (master):
  6fbb512c648347920f714a831b0e1b13266c60fef157fd93922092e04bb281ec
  c2918d6bd6ffce7e6602463753188fde022d04763bc30cd5d720829ddcff5603
```

---

### EncryptedDmEnvelope

Signing bytes for a 1:1 E2E encrypted DM. Signed by the **sender's**
Ed25519 identity key; the hub recomputes these bytes and verifies the
signature before storing the envelope.

```
prefix        : "wavvon/dm-ciphertext/v1\0"   (24 bytes incl. NUL)
conv_id       : write_str(conv_id)
ciphertext_hex: write_str(ciphertext_hex)
nonce_hex     : write_str(nonce_hex)
dh_pubkey_hex : write_str(dh_pubkey_hex)
```

Note: the hex fields are length-prefixed **hex strings**, not raw bytes.

**Test vector** — conv_id = `"conv123"`, dh_pubkey = `master_dh_pub`:

```
signing_bytes:
  776176766f6e2f646d2d636970686572746578742f76310007000000636f6e76
  3132331400000036333639373036383635373237343635373837341800000030
  3130323033303430353036303730383039306130623063400000003461333830
  3764303634643037373138316363303730393839653736383931643230646361
  353535393534386463326337376331613530323733383832623338

signature (master):
  6d41d6b3f9f4c5b5d87a7d819f4e9b2e1a1340c3aa97cf044037f926c63710dd
  3edeb5bc66d9dfa89fc0d9fe2a67b8a28c6c5908f42b947b3551c04dbf113709
```

---

### Double-ratchet DM envelope (`dm-ciphertext/v2`)

The 1:1 envelope once a conversation runs the double ratchet. The nonce is
derived from the message key, so it is not transmitted; the ratchet position
is.

```
prefix        : "wavvon/dm-ciphertext/v2\0"   (24 bytes incl. NUL)
conv_id       : write_str(conv_id)
message_index : write_u32_le(message_index)
prev_count    : write_u32_le(prev_count)
ciphertext_hex: write_str(ciphertext_hex)
dh_pubkey_hex : write_str(ratchet_dh_pubkey_hex)
```

**Test vector** — conv_id = `"conv123"`, message_index = 7, prev_count = 3,
dh_pubkey = `master_dh_pub`:

```
signing_bytes:
  776176766f6e2f646d2d636970686572746578742f76320007000000636f6e76
  3132330700000003000000140000003633363937303638363537323734363537
  3837344000000034613338303764303634643037373138316363303730393839
  6537363839316432306463613535353935343864633263373763316135303237
  33383832623338

signature (master):
  ec785f82324fc2929119872fd005f90836f8b05e961e4df569bb9036c600f68a
  f3ff8492020c296a5c3fca8ddb9de584ef49e7a2bc4bdcb83b88bfb8c6ea8b0c
```

---

### GroupEncryptedEnvelope

Signing bytes for a group E2E encrypted DM (sender-key scheme). Signed
by the sender's Ed25519 identity key.

```
prefix            : "wavvon/group-dm-ciphertext/v1\0"   (30 bytes incl. NUL)
conv_id           : write_str(conv_id)
sender_key_version: write_str(decimal string of u32)
iteration         : write_str(decimal string of u32)
ciphertext_hex    : write_str(ciphertext_hex)
nonce_hex         : write_str(nonce_hex)
```

Note: `sender_key_version` and `iteration` are length-prefixed
**decimal strings** (e.g. `1` → `01000000 31`), not raw integers.

**Test vector** — conv_id = `"conv123"`, sender_key_version = 1,
iteration = 2:

```
signing_bytes:
  776176766f6e2f67726f75702d646d2d636970686572746578742f7631000700
  0000636f6e763132330100000031010000003214000000363336393730363836
  3537323734363537383734180000003031303230333034303530363037303830
  39306130623063

signature (master):
  d2788d4211a7fae57b17eae2cb74b56bd8a587ee9a9a57fd1ff0f048d0a86e25
  6786bbdbc486f7754a6dac4975c2b25a2f9b0a7c73c288056e4b4938d6878b07
```

---

### Sender-key distribution (PushSenderKeyRequest)

Signing bytes for a group sender-key distribution push. Signed by the
sender's Ed25519 identity key.

```
prefix            : "wavvon/group-key-dist/v1\0"   (25 bytes incl. NUL)
conv_id           : write_str(conv_id)
sender_key_version: write_str(decimal string of u32)
per recipient     : write_str(recipient_pubkey)
                    write_str(wrapped_key_hex)
```

Recipients are sorted by `recipient_pubkey` (byte-wise ascending)
before encoding, so the signature is independent of submission order.
There is **no count prefix** before the recipient list.

**Test vector** — conv_id = `"conv123"`, sender_key_version = 1,
recipients supplied unsorted as
`[(subkey_pub, "55667788"), (master_pub, "11223344")]`
(canonical sort puts `master_pub` first):

```
signing_bytes:
  776176766f6e2f67726f75702d6b65792d646973742f76310007000000636f6e
  7631323301000000314000000037396235353632653866653635346639343037
  3862313132653861393862613739303166383533616536393562656437653065
  3339313062616430343936363408000000313132323333343440000000653766
  3136326131306265633535396166656131393565346463653834623639353638
  6435643263623039363365623434366330363835653262313766326630080000
  003535363637373838

signature (master):
  b3edd408f6a0700da3a9445be38cc6de2dcee4a927049b98e9f423e9654ee0b9
  c6adf9ff9ff4364f8ccd4f629d672b0c9cb517a0bb5b4e4de200f8a66f88fd04
```

---

### Voice sender-key wrap (voice-transport-v2)

Not a signed envelope — an AEAD construction (sender authenticity comes
from the static-static X25519 DH; only the claimed sender's static key
can derive the wrap key). Canonical impl:
`crates/identity/src/voice.rs` (Wavvon-server); design in
[voice-transport-v2.md](voice-transport-v2.md).

```
shared    : X25519(sender_scalar_from_ed25519_seed, recipient_x25519_pub)
wrap_key  : HKDF-SHA256(ikm=shared, salt=channel_id UTF-8,
                        info="wavvon/voice-key/v1")      (NO NUL — HKDF info)
plaintext : sender_key[32] || nonce_salt[4] || key_id_be[4]   (40 bytes)
ciphertext: AES-256-GCM(wrap_key, nonce[12], plaintext)  (+16-byte tag)
```

**Test vector** — sender seed `61..80`, recipient seed `81..a0`
(recipient X25519 pub derived from seed), channel_id `"chan-vector-1"`,
sender_key `c1..e0`, nonce_salt `aabbccdd`, key_id 99, wrap nonce
`0102030405060708090a0b0c`:

```
ciphertext:
  98c781916feb2ea99f7dbf23f15fd58bb9ab8613ec348ebe8c93814ee695a11d
  e59ce0341e00d354b9ff665b5ab38d27a0ab526c71cf495e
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

### E2E DM encryption (dm_key_v1, dr_session, group_ratchet, group_key_wrap)

Not signed envelopes: the key derivations and AEAD behind the DM envelopes
above. Canonical impl: `crates/identity/src/dm.rs` (Wavvon-server); scheme in
[e2e-encryption.md](e2e-encryption.md), what a program implements in
[sdk-dm.md](sdk-dm.md). Every ciphertext is AES-256-GCM, tag appended; every
HKDF is SHA-256 and no info string carries a NUL. Static DH keys are the
X25519 scalars of the Ed25519 seeds.

```
dm_key_v1      key   = HKDF(X25519(me, peer), salt=conv_id, info="wavvon/dm-key/v1")
dr_session     rk0   = HKDF(X25519(static, static), salt=conv_id, info="wavvon/dr-init/v2")
               KDF_RK(rk, dh) = HKDF(ikm=dh, salt=rk, info="wavvon/dr-rk/v2", 64) -> (rk', ck)
               KDF_CK(ck)     = HKDF(ikm=ck, no salt, info="wavvon/dr-ck-step/v2", 64) -> (mk, ck')
               nonce          = HKDF(ikm=mk, no salt, info="wavvon/dr-nonce/v2", 12)
group_ratchet  msg_key  = HKDF(ck, salt=iteration_be[4], info="wavvon/group-msg/v1")
               next_ck  = HKDF(ck, salt=iteration_be[4], info="wavvon/group-chain/v1")
               nonce    = 0[8] || iteration_be[4]
group_key_wrap key  = HKDF(X25519(me, member), salt=conv_id, info="wavvon/group-key-dist/v1")
               plaintext = chain_key[32] || iteration_be[4]   (36 bytes)
```

The initiator's first sending chain is `KDF_RK(rk0, X25519(eph, their static))`;
the responder derives the same chain from the first envelope's `dh_pubkey`,
then seeds its own sending chain with a fresh ratchet key. The vectors in
`wire-vectors.json` carry the fixed inputs (seeds, ephemeral scalars, nonces,
plaintext) and every intermediate key and ciphertext: `dm_key_v1` (`key`,
`ciphertext`), `dr_session` (`rk0` through `reply_step_ckr`: message 0, the
reply, and the initiator's DH-ratchet step on it), `group_ratchet` (iteration 2)
and `group_key_wrap`.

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

### Group DM member change

```
prefix          : "wavvon/dm-member-change/v1\0"   (27 bytes incl. NUL)
conversation_id : write_str(conversation_id)
actor           : write_str(actor)          canonical pubkey of who made the change
added           : write_str_vec(added)
removed         : write_str_vec(removed)
issued_at       : write_u64_le(issued_at)   unix seconds
```

Signed by the actor and sent as `signed` with `POST /conversations/{id}/members`
(an add) or as the body of `DELETE /conversations/{id}/members/{pubkey}` (a
leave), with `signer_cert` when the signing key is not the actor's own. The
hub carries it to every other member's hub at `POST /federation/dm-member-change`,
which applies it only from an actor already on its roster, removes nobody but
the actor, and ignores a change no newer than the last it applied for that
member. Advertised as `dms.group.signedmembers`. Vector (`"conv-1"`,
`"actor"`, added `["new-a", "new-b"]`, removed `[]`, `1_700_000_000`, master
seed `0x01 … 0x20`):

```
signing bytes:
  776176766f6e2f646d2d6d656d6265722d6368616e67652f76310006000000636f6e762d31050000006163746f7202000000050000006e65772d61050000006e65772d620000000000f1536500000000
signature:
  1a141f3f3d17e7aac9ecfb851df6d4cc4ea7d0dd46aa87658a21c4d53e2efd9290578d11f1dafcc51131325fe4e85de005e73e524bda4d2751d68b9e21b35b00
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
