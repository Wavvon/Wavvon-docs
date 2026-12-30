# Wire Format Specification

Canonical byte-level reference for every signed binary envelope produced by
the `identity` crate (`crates/identity/src/wire.rs` in Wavvon-server). This spec
spans four feature areas: the identity and its control chain (ControlRecord), multi-device identity (SubkeyCert, Pairing*,
RevocationEntry, HomeHubList, DeviceKeyRecord, DeviceKeyRetirement, DeviceIdlePolicy), recovery by guardians (RecoveryPolicy,
RecoveryRequest, FactorAttestation, RecoveryVouch, RecoveryCancel), E2E encrypted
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

Seeds, keys, nonces and byte inputs are named fixtures in the `fixtures` object
of `wire-vectors.json`; a value beginning with `@` refers to the fixture of that
name. The genesis key, the controller keys and the device subkeys are all
fixtures (a controller key is random in production, never derived from words).
A `device_id` is 16 random bytes written as 32 lowercase hex characters. Every
output below is copied from the vectors; the file is the authority.

---

## Envelope layouts

### ControlRecord

One record of an identity control chain. The identity id is the public key of a
one-time genesis key; that key signs record 0 and is then dropped. Record 0
names the first controller key and the master device subkey. A **transfer**
(record n) is signed by the OUTGOING controller; a **recovery** is signed by the
INCOMING controller and carries the guardians' evidence. `record_hash` =
SHA-256(signing_bytes || signature bytes); `prev_hash` is the previous
record `record_hash` (empty for genesis). `evidence` rides beside a recovery
record and is not signed: `evidence_hash` binds it.

```
prefix            : "wavvon/identity-control/v1\0"
identity_id       : write_str
sequence          : write_u64_le
prev_hash         : write_str
kind              : write_str("genesis" | "transfer" | "recovery")
controller_pubkey : write_str
controller_subkey : write_str     (the master device own subkey)
carried_subkeys   : write_str_vec, sorted
carried_records   : write_str_vec, sorted   (hashes of the home hub list, the
                                            recovery policy, each idle policy)
issued_at         : write_u64_le
evidence_hash     : write_str      (empty unless kind is recovery)
```

**Test vector** `control_genesis`: ControlRecord 0, tag wavvon/identity-control/v1: identity_id, sequence, prev_hash, kind, controller_pubkey, controller_subkey, carried_subkeys (sorted), carried_records (sorted), issued_at, evidence_hash (each string length-prefixed). Signed by the genesis key (the identity id). record_hash = SHA-256(signing_bytes || signature).

```
signing_bytes:
  776176766f6e2f6964656e746974792d636f6e74726f6c2f7631004000000064
  3034616232333237343262623461623361313336386264343631356534653664
  3032323461623731613031366261663835323061333332633937373837333700
  00000000000000000000000700000067656e6573697340000000373962353536
  3265386665363534663934303738623131326538613938626137393031663835
  3361653639356265643765306533393130626164303439363634400000006537
  6631363261313062656335353961666561313935653464636538346236393536
  3864356432636230393633656234343663303638356532623137663266300000
  00000000000000f153650000000000000000

signature (genesis key):
  5198d1bc54054b1f4633d01d274bd56136ebffbb3bb9e212b18fa31f0a397859
  d99f619cb44c08df1a1d930c15c19ce95f686d9b0661ead788203b6f53bc0d04

record_hash:
  e2eb0eb742717438ca2681145fe294deee7396e83bd962bb492327800eab1b93
```

Transfer and recovery vectors: `control_transfer`, `control_recovery` in `wire-vectors.json`.

**Validity.** A controller-signed record (certificate, home hub list, revocation, idle policy, recovery policy) is live when it was signed in the era of the head (`control_seq` equals the head sequence) or is carried by the head (subkeys by pubkey, other records by hash). A transfer must carry the new and the old master device subkeys; a recovery carries exactly the home hub list hash and the policy hash it used. A controller key is never reused within a chain. The policy a recovery uses must be in `carried_records` of the record it extends. **Forks**, judged at the first record where two chains part: a recovery wins over a transfer whatever the length of either branch; between two recoveries the lower record hash wins; two transfers are a conflict and neither is taken.

---

### HomeHubList

Signed by the controller key of era `control_seq`.

```
prefix      : "wavvon/home-hub-list/v2\0"
identity_id : write_str
control_seq : write_u64_le
hubs        : write_str_vec
issued_at   : write_u64_le
sequence    : write_u64_le
```

**Test vector** `home_hub_list`: HomeHubList v2: identity_id, control_seq (u64), hubs (count + length-prefixed), issued_at, sequence. Signed by the controller key of era control_seq.

```
signing_bytes:
  776176766f6e2f686f6d652d6875622d6c6973742f7632004000000064303461
  6232333237343262623461623361313336386264343631356534653664303232
  3461623731613031366261663835323061333332633937373837333701000000
  00000000010000001300000068747470733a2f2f6875622e6578616d706c6500
  f15365000000000100000000000000

signature (controller):
  1c8c8b872555d982de2d08f439d279534f4ba751d79fed0b845c9e389381ed8e
  89740e60c227f8608304db7879687814817fca0de995c7fcab6c023ab3bee40b
```

---

### SubkeyCert

Signed by the controller key of era `control_seq`.

```
prefix        : "wavvon/subkey-cert/v2\0"
identity_id   : write_str
control_seq   : write_u64_le
subkey_pubkey : write_str
device_label  : write_str
issued_at     : write_u64_le
not_after     : 0x00 if None, else 0x01 + write_u64_le(t)
fallback_hubs : write_str_vec
```

**Test vector** `subkey_cert`: SubkeyCert v2 signed by the era-0 controller key, no expiry, no fallback hubs. Live under a head that carries the subkey (control_transfer does).

```
signing_bytes:
  776176766f6e2f7375626b65792d636572742f76320040000000643034616232
  3332373432626234616233613133363862643436313565346536643032323461
  6237316130313662616638353230613333326339373738373337000000000000
  0000400000006537663136326131306265633535396166656131393565346463
  6538346236393536386435643263623039363365623434366330363835653262
  313766326630060000006c6170746f7000f15365000000000000000000

signature (controller):
  63b1689f1e467ef988fcb430fb25cf43fe6af88e50ac80ac2c14a6670170dfdd
  66cf7eb6fb7eb6d547ec224acce9763e821d0e7e79257fd282f76e98553a6203
```

---

### RevocationEntry

Signed by the controller key of era `control_seq`.

```
prefix        : "wavvon/revocation/v2\0"
identity_id   : write_str
control_seq   : write_u64_le
subkey_pubkey : write_str
revoked_at    : write_u64_le
```

**Test vector** `revocation`: RevocationEntry signed by the master key.

```
signing_bytes:
  776176766f6e2f7265766f636174696f6e2f7632004000000064303461623233
  3237343262623461623361313336386264343631356534653664303232346162
  3731613031366261663835323061333332633937373837333701000000000000
  0040000000653766313632613130626563353539616665613139356534646365
  3834623639353638643564326362303936336562343436633036383565326231
  3766326630f4f2536500000000

signature (controller):
  551d12a0a8c1c7bd434450b5c448cabca66f3ac86e13f4f069bb29cd4a6814d6
  6f48d82b6d9772a99bd3119209e02df0793e1eea4567a7fc39511822e66e240f
```

---

### SignedPrefsBlob

Signed by any linked device subkey, which presents its `SubkeyCert` as
`signer_cert` (not part of the signing bytes; a reader checks it against the chain).
The hash is over the raw ciphertext bytes, not the hex string.

```
prefix        : "wavvon/prefs-blob/v2\0"
identity_id   : write_str
blob_version  : write_u64_le
sha256_digest : SHA-256(ciphertext_bytes)   (32 bytes, raw)
signer_pubkey : write_str
```

**Test vector** `prefs_blob`: SignedPrefsBlob v2 over the ciphertext bytes (hex("ciphertext")), signed by a linked device's subkey; signer_cert (the subkey_cert vector) travels beside it.

```
signing_bytes:
  776176766f6e2f70726566732d626c6f622f7632004000000064303461623233
  3237343262623461623361313336386264343631356534653664303232346162
  3731613031366261663835323061333332633937373837333701000000000000
  00305531dcc50ebca31cf1d5b31e9fc76ed51f66b3b6dd5a030c6539ae6532f9
  7940000000653766313632613130626563353539616665613139356534646365
  3834623639353638643564326362303936336562343436633036383565326231
  3766326630

signature (device subkey):
  40760c122c6a5537b288c706403554ae9f7d1c59914f811ad2a826357e402df8
  03d0716d13d11d997db2798b45e9332e656576437bb4c02c8b85010c23a02105
```

---

### PairingOffer

Signed by the controller key; only the master device issues one. It is bound to the chain head it was made against, which the hub checks (409 on a mismatch).

```
prefix        : "wavvon/pairing-offer/v2\0"
identity_id   : write_str
control_seq   : write_u64_le
head_hash     : write_str
home_hubs     : write_str_vec
pairing_token : write_str
issued_at     : write_u64_le
expires_at    : write_u64_le
```

**Test vector** `pairing_offer`: PairingOffer signed by the master key; expires 300 s after issue.

```
signing_bytes:
  776176766f6e2f70616972696e672d6f666665722f7632004000000064303461
  6232333237343262623461623361313336386264343631356534653664303232
  3461623731613031366261663835323061333332633937373837333701000000
  0000000040000000373935393137323066626335323162373239663230376364
  6163376336373633313565336233623134656138613565333766393531363664
  6165653861333664010000001300000068747470733a2f2f6875622e6578616d
  706c6506000000746f6b31323300f15365000000002cf2536500000000

signature (controller):
  848436eba9ce79f10e8805b8f12c9502f7e0acbe53c6c960e33b5c36776c9587
  3fd1a9d2e2834e5d2c7704bfe6294c9c21d4a4779e94d43ae6669f09e7a6bb03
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

A device own DM and voice key. Signed by the device subkey; the controller `SubkeyCert` for that subkey (`signer_cert`) travels beside it and is not part of the signing bytes. The X25519 key never changes for a `device_id`.

```
prefix        : "wavvon/device-dh-key/v1\0"
identity_id   : write_str
device_id     : write_str
signer_pubkey : write_str
dh_pubkey_hex : write_str
label         : write_str
issued_at     : write_u64_le
```

**Test vector** `device_dh_key`: DeviceKeyRecord, tag wavvon/device-dh-key/v1: identity_id, device_id, signer_pubkey, dh_pubkey_hex, label (each length-prefixed), issued_at (u64 LE). Signed by the device's subkey; signer_cert (the subkey_cert vector) travels beside it and is not part of the signing bytes.

```
signing_bytes:
  776176766f6e2f6465766963652d64682d6b65792f7631004000000064303461
  6232333237343262623461623361313336386264343631356534653664303232
  3461623731613031366261663835323061333332633937373837333720000000
  3030313132323333343435353636373738383939616162626363646465656666
  4000000065376631363261313062656335353961666561313935653464636538
  3462363935363864356432636230393633656234343663303638356532623137
  6632663040000000643839653362616437393433376462656439663834333431
  3833303466343630666630356337666538316665346139353737613830346362
  3933363766663636060000006c6170746f7064f1536500000000

signature (device subkey):
  18a710bbf0f6ac5e543d4681ed383fbc8354a898ae0b0295e2ae7e92867e6b21
  e872170805e819447eaf581cd88c99af21316172b101cbf498d877f4847b0504
```

---

### DeviceKeyRetirement

Signed by the controller (valid only in the era named by `control_seq`) or by the retiring device own subkey. Final: the `device_id` is never listed again.

```
prefix      : "wavvon/device-retire/v2\0"
identity_id : write_str
control_seq : write_u64_le
device_id   : write_str
retired_at  : write_u64_le
```

**Test vector** `device_retire`: DeviceKeyRetirement, tag wavvon/device-retire/v2: identity_id, control_seq (u64), device_id (length-prefixed), retired_at (u64 LE). The same bytes are signed by the head's controller key (signature) or by the retired device's own subkey (signature_by_device).

```
signing_bytes:
  776176766f6e2f6465766963652d7265746972652f7632004000000064303461
  6232333237343262623461623361313336386264343631356534653664303232
  3461623731613031366261663835323061333332633937373837333701000000
  0000000020000000303031313232333334343535363637373838393961616262
  6363646465656666c8f1536500000000

signature (controller):
  375266895fcd2e1fb409485b4af4dea488390cfb0ed6488e445ed25b2ff97725
  6e1158c631e1aed59c0d45fe929451305822b63f788e2ce2c9903ae7f2a5f802
```

---

### DeviceIdlePolicy

Signed by the controller only; a linked device cannot change its own limit. `max_idle_days` 0 is never; the highest `sequence` wins.

```
prefix        : "wavvon/device-idle/v2\0"
identity_id   : write_str
control_seq   : write_u64_le
device_id     : write_str
max_idle_days : write_u32_le
sequence      : write_u64_le
issued_at     : write_u64_le
```

**Test vector** `device_idle`: DeviceIdlePolicy, tag wavvon/device-idle/v2: identity_id, control_seq (u64), device_id (length-prefixed), max_idle_days (u32 LE, 0 = never), sequence (u64 LE), issued_at (u64 LE). Signed by the controller key only. Era 0, carried by control_transfer.

```
signing_bytes:
  776176766f6e2f6465766963652d69646c652f76320040000000643034616232
  3332373432626234616233613133363862643436313565346536643032323461
  6237316130313662616638353230613333326339373738373337000000000000
  0000200000003030313132323333343435353636373738383939616162626363
  6464656566665a00000003000000000000002cf2536500000000

signature (controller):
  b6c3d4c6d2e446b620e515ebaa1e3e48f3300035175a5f94ef79d12ea8219c51
  57fd3506c18c8f8df5188208cbe1902c98a781a5c7e8ebece67d040b197c1207
```

---

### ControllerCandidate

A linked device offers a new controller key for a transfer. Signed by the candidate key, bound to the chain head.

```
prefix           : "wavvon/controller-candidate/v1\0"
identity_id      : write_str
head_hash        : write_str
candidate_pubkey : write_str
subkey           : write_str
```

**Test vector** `controller_candidate`: ControllerCandidate, tag wavvon/controller-candidate/v1: identity_id, head_hash, candidate_pubkey, subkey (length-prefixed). Signed by the candidate device's subkey.

```
signing_bytes:
  776176766f6e2f636f6e74726f6c6c65722d63616e6469646174652f76310040
  0000006430346162323332373432626234616233613133363862643436313565
  3465366430323234616237316130313662616638353230613333326339373738
  3733374000000065326562306562373432373137343338636132363831313435
  6665323934646565653733393665383362643936326262343932333237383030
  6561623162393340000000616463313430313166383264316335366439353661
  6134663964373364383835383336316136303630343835323565306430386336
  3338646337356464386337400000003137636237396662326234313230663262
  3165633635653431393864366530386232386538313366656230316534613430
  303833396238356531383038306365

signature (candidate key):
  174769f2e13d2fa2626c6e1e35ff4ff2df4720ef379fc2bece4680e972e2481a
  939c077756178a0592ccb2d64b05c1bd6170fdb78b65ff0c6ab2b43e07e1da03
```

---

### RecoveryPolicy

What the user chose and signed: guardians (factors), a threshold K from 1 to the number of guardians (at least one), a wait (at least 86400 seconds) and the home hubs that run recovery. A home hub H could reach K alone when (TOTP factors + admin factors whose `admin_hub` is H) is at least K: valid, and a client warns. A recovery that proves every guardian is locked against its cancel when there are two or more and no home hub reaches all of them that way. Vector: `recovery_policy_rules`. Before `wavvon-identity` 0.11.0 fewer than two guardians, K = 1 and a policy one hub could complete were invalid. Factor kinds: `phrase`, `totp`, `passkey`, `friend`, `admin`. The passkey datum is `hub_pubkey|rp_id|credential_id|alg|spki_hex`.

```
prefix       : "wavvon/recovery-policy/v1\0"
identity_id  : write_str
control_seq  : write_u64_le
sequence     : write_u64_le
threshold    : write_u32_le
wait_seconds : write_u64_le
home_hubs    : count (u32) then, sorted by hub_pubkey: write_str(url), write_str(hub_pubkey)
factors      : count (u32) then, sorted by factor_id: write_str(factor_id), write_str(kind),
               admin_hub as 0x00 or 0x01 + write_str, public_data as sorted write_str_vec
issued_at    : write_u64_le
```

**Test vector** `recovery_policy`: RecoveryPolicy, tag wavvon/recovery-policy/v1: identity_id, control_seq, sequence (u64), threshold (u32), wait_seconds (u64), home_hubs sorted by hub_pubkey (count, url, hub_pubkey), factors sorted by factor_id (count; factor_id, kind, admin_hub as u8 flag + string, public_data sorted as count + strings), issued_at. Signed by the controller of era control_seq. The passkey datum is hub_pubkey|rp_id|credential_id|alg|spki_hex.

```
signing_bytes:
  776176766f6e2f7265636f766572792d706f6c6963792f763100400000006430
  3461623233323734326262346162336131333638626434363135653465366430
  3232346162373161303136626166383532306133333263393737383733370000
  0000000000000100000000000000020000008051010000000000020000001500
  000068747470733a2f2f6875622d622e6578616d706c65400000003334623464
  3930343331353663623664636630626562306132393439623735353963393430
  6432626362366462653863353361396233303237386533613734361500000068
  747470733a2f2f6875622d612e6578616d706c65400000006336383232363337
  6337643331306563353736323762653030626132353964323533373439663461
  6166363434343730636666626535336133356637333234320300000009000000
  662d706173736b657907000000706173736b657900010000000f010000633638
  3232363337633764333130656335373632376265303062613235396432353337
  34396634616166363434343730636666626535336133356637333234327c6875
  622d612e6578616d706c657c6330666665657c2d377c33303539333031333036
  3037326138363438636533643032303130363038326138363438636533643033
  3031303730333432303030343734333162313866303535616338373362316562
  3764373464383731366164316533646630363930386230306363326639303131
  3533663865623634323831383438363763306664616233333963366334393061
  3339616537303464323962356234633266313234343335306132393035393632
  32636634396234323131353508000000662d7068726173650600000070687261
  7365000200000040000000663230626561343432636561313237333266336665
  6663366566373930363566666663666533623234353439663032616133333433
  6661343535363765626161400000006662333131363061396630306639643839
  3262633439643534363464336237646235613435633661646637363436383264
  61393161363162383733636539313206000000662d746f747004000000746f74
  70000000000084f4536500000000

signature (controller):
  b8e2c65418bdb687abd119d92750c7c7c7c9f50f91e4cf3a1d1ac14fbaa7ce9c
  cb3415ad95b679ab72db06a3c28e80e48a55a7a2d52dbd22177321d8b80dd501

record_hash:
  9c1ea1c6104c5ec7716b848ffdd53291bb5644d15d5d4509cd01a989826e7a82
```

---

### RecoveryRequest

Signed by the NEW controller key. `request_hash` = SHA-256(signing_bytes || signature). The passkey challenge is SHA-256 of the signing bytes.

```
prefix         : "wavvon/recovery-request/v2\0"
identity_id    : write_str
request_id     : write_str
running_hub    : write_str      (hub pubkey)
based_on_seq   : write_u64_le
policy_hash    : write_str
home_hubs_hash : write_str
new_controller : write_str
new_subkey     : write_str
device_label   : write_str
opened_at      : write_u64_le
```

**Test vector** `recovery_request`: RecoveryRequest v2, tag wavvon/recovery-request/v2: identity_id, request_id, running_hub, based_on_seq (u64), policy_hash, home_hubs_hash, new_controller, new_subkey, device_label (length-prefixed), opened_at. Signed by the NEW controller key. request_hash = SHA-256(signing_bytes || signature); a passkey challenge is SHA-256(signing_bytes).

```
signing_bytes:
  776176766f6e2f7265636f766572792d726571756573742f7632004000000064
  3034616232333237343262623461623361313336386264343631356534653664
  3032323461623731613031366261663835323061333332633937373837333708
  0000007265712d30303031400000006336383232363337633764333130656335
  3736323762653030626132353964323533373439663461616636343434373063
  6666626535336133356637333234320100000000000000400000003963316561
  3163363130346335656337373136623834386666646435333239316262353634
  3464313564356434353039636430316139383938323665376138324000000034
  6435373663613263363266616434663361633165306533373263626639386366
  3834393665656461343939616465333139373361636533663433643861643540
  0000006164633134303131663832643163353664393536616134663964373364
  3838353833363161363036303438353235653064303863363338646337356464
  3863374000000064373539373933626263313361323831396138323763373661
  6462366662613861343961656530303766343966326430393932643939623832
  356164326334380a0000006e6577206c6170746f70a077556500000000

signature (new controller):
  fd2f8f12b1d632c962f0b6a69345d32ea5a501a57ea92e589c8cc107d75aa89f
  f1a2613854efd69e66c46c1f8249f959437b74171ef892a06f9fe05fbc26f107
```

---

### FactorAttestation

A hub attests that a factor was proven (TOTP, passkey, admin approval, friend approval). Signed by the attesting hub key.

```
prefix       : "wavvon/factor-attestation/v1\0"
identity_id  : write_str
request_hash : write_str
factor_id    : write_str
kind         : write_str
hub_pubkey   : write_str
attested_at  : write_u64_le
```

**Test vector** `factor_attestation`: FactorAttestation, tag wavvon/factor-attestation/v1: identity_id, request_hash, factor_id, kind, hub_pubkey (length-prefixed), attested_at. Signed by the hub key: a TOTP attestation by the running hub, an admin one by the admin's hub.

```
signing_bytes:
  776176766f6e2f666163746f722d6174746573746174696f6e2f763100400000
  0064303461623233323734326262346162336131333638626434363135653465
  3664303232346162373161303136626166383532306133333263393737383733
  3740000000383363636632323762346433323632623965623030623861653965
  6432303531613834653132313333666131323666373938643963653434333461
  613861636206000000662d746f747004000000746f7470400000006336383232
  3633376337643331306563353736323762653030626132353964323533373439
  6634616166363434343730636666626535336133356637333234320478556500
  000000

signature (hub):
  799b9a06d4f0cf72828b84a913cf6c81b5c366fc0cfca8fa501b140767c63fa3
  9869630c392aff3bb92c3307b51ac02b006fd12d62e1b13b39e03d72f7b9f80a
```

---

### RecoveryVouch

The running hub vouches once K factors are proven and the wait has elapsed. Signed by the hub key.

```
prefix       : "wavvon/recovery-vouch/v1\0"
hub_pubkey   : write_str
request_hash : write_str
factor_ids   : write_str_vec, sorted
opened_at    : write_u64_le
vouched_at   : write_u64_le
```

**Test vector** `recovery_vouch`: RecoveryVouch, tag wavvon/recovery-vouch/v1: hub_pubkey, request_hash, factor_ids (sorted, count + strings), opened_at, vouched_at. Signed by the hub key.

```
signing_bytes:
  776176766f6e2f7265636f766572792d766f7563682f76310040000000633638
  3232363337633764333130656335373632376265303062613235396432353337
  3439663461616636343434373063666662653533613335663733323432400000
  0038336363663232376234643332363262396562303062386165396564323035
  3161383465313231333366613132366637393864396365343433346161386163
  620200000008000000662d70687261736506000000662d746f7470a077556500
  00000020c9566500000000

signature (hub):
  f5ce912c0c5b88e6cd2fc6e7597e16b41f259c76c18e61a53c63ac7ea646b179
  4d0beab6031ae36ce07f6321e7f459c6d5a0dd87f35026e428dc77b74f9c9b0a
```

---

### RecoveryCancel

Cancels an open request. Signed by the controller.

```
prefix       : "wavvon/recovery-cancel/v1\0"
identity_id  : write_str
request_hash : write_str
cancelled_at : write_u64_le
```

**Test vector** `recovery_cancel`: RecoveryCancel, tag wavvon/recovery-cancel/v1: identity_id, request_hash, cancelled_at. Signed by the head's controller key (control_transfer's).

```
signing_bytes:
  776176766f6e2f7265636f766572792d63616e63656c2f763100400000006430
  3461623233323734326262346162336131333638626434363135653465366430
  3232346162373161303136626166383532306133333263393737383733374000
  0000383363636632323762346433323632623965623030623861653965643230
  3531613834653132313333666131323666373938643963653434333461613861
  63629479556500000000

signature (controller):
  08ac3699fd9335e18acacb06e9e3f633f3ab612f65c883417822ba35e8b802fc
  33919227308ba26438110f41e47b42b39a9974291f36b05fcba7dc3cf593140a
```

---

### GuardianAcceptance and GuardianApproval

A friend guardian accepts the role (acceptance, signed by the friend) and later approves a request (approval, signed by the friend). The policy stores `commitment` = SHA-256(salt bytes || friend id bytes), so the policy does not name the friend.

```
acceptance : "wavvon/guardian-acceptance/v1\0"  identity_id, friend_id, accepted_at (u64)
approval   : "wavvon/guardian-approval/v1\0"    identity_id, request_hash, factor_id, salt, approved_at (u64)
```

**Test vector** `guardian_approval`: GuardianApproval, tag wavvon/guardian-approval/v1: identity_id, request_hash, factor_id, salt, approved_at. commitment = SHA-256(salt bytes || friend id bytes), what the policy stores.

```
signing_bytes:
  776176766f6e2f677561726469616e2d617070726f76616c2f76310040000000
  6430346162323332373432626234616233613133363862643436313565346536
  6430323234616237316130313662616638353230613333326339373738373337
  4000000038336363663232376234643332363262396562303062386165396564
  3230353161383465313231333366613132366637393864396365343433346161
  3861636208000000662d667269656e6420000000306630653064306330623061
  30393038303730363035303430333032303130306878556500000000

signature (friend):
  687d43a6049828b9840dbc51cf0918996e7678da5581a39eac256e3a0e8ba91f
  7a4392371928bb0738ee7ec2ea03efff37b7796e9df3ceed48c3a91236e85003
```

---

### Recovery evidence and factor proofs

The evidence of a recovery `ControlRecord` (field `evidence`, not signed) is
`{request, policy, proofs, vouch}`. Its hash, which the record's
`evidence_hash` binds, is SHA-256 of:

```
prefix : "wavvon/recovery-evidence/v1\0"
        write_str(request_hash), write_str(policy_hash), write_str(vouch_hash),
        write_str_vec(sorted proof digests)
```

where each hash is the signed-record hash (SHA-256 of signing bytes and
signature) and a proof digest is the lowercase hex SHA-256 of a kind byte and
the proof's identifying parts: `1` phrase (factor_id, signature), `2` TOTP
and `3` admin (the attestation's record hash), `4` passkey (factor_id,
hub_pubkey, then the assertion's credential id, authenticator data, client data
JSON and signature, each length-prefixed), `5` friend (factor_id, the
approval's record hash), each string written with `write_str`. A verifier
checks the request, then the policy against the previous era (it must be live
there), then the vouch (a home hub of the policy that ran the request, the wait
elapsed, at least K distinct factors) and every proof against its factor; a TOTP
attestation must be signed by the vouching hub and an admin attestation by the
factor's `admin_hub`. The JSON of a proof is tagged by `kind` (`phrase`,
`totp`, `admin`, `passkey`, `friend`).

### Recovery phrase guardian

24 BIP39 words of 32 bytes of entropy, generated when the user adds the guardian (never at identity creation). Ed25519 key = HKDF-SHA256(entropy, info `wavvon/recovery-phrase/v1`), X25519 key = HKDF-SHA256(entropy, info `wavvon/recovery-phrase-dh/v1`). The proof signs `"wavvon/recovery-phrase-proof/v1\0"`, `write_str(request_hash)`, `write_str(factor_id)`. Vector: `recovery_phrase`.

### Authenticator code

A code sent to the running hub goes with a signature of `"wavvon/recovery-totp-code/v1\0"`, `write_str(request_hash)`, `write_str(factor_id)`, `write_str(code)` by the request's **new controller** key. The hub refuses a code without it, and only a signed code counts as one of the five tries. Vector: `recovery_totp_code`.

### WebAuthn passkey proof

Verified in pure Rust (ES256, RS256 and EdDSA). The `clientDataJSON` challenge must be the base64url of the request challenge, the origin must be served from `rp_id`, `authenticator_data` starts with SHA-256(`rp_id`) with the user-present flag, and the signature covers `authenticator_data || SHA-256(client_data_json)`. The public key is a SubjectPublicKeyInfo DER. Vectors: `webauthn_es256`, `webauthn_rs256`, `webauthn_eddsa`.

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

### DM plaintext

What the v3 body seals: UTF-8 JSON. `content` (string) is always there;
`attachments` (the descriptors the clients write) only when not empty;
`guardian` only on a recovery guardian invitation or its answer (decisions.md,
"A guardian invitation is a direct message"):

```text
{"type":"invitation","identity_id":"<inviter's id, 64 hex>"}
{"type":"acceptance","acceptance":<GuardianAcceptance, as in "GuardianAcceptance and GuardianApproval">}
{"type":"decline","identity_id":"<inviter's id>"}
```

A decoder keeps a `guardian` it recognises and drops one it does not, and
reads the message as its `content` either way; nothing in the object is
trusted until checked (an acceptance verifies on its own, and its
`identity_id` must be the inviter's). Field order is free: the bytes are
sealed, not signed.

A poll and an event ride the same way (decisions.md, "Every chat is the
same chat"): the hub cannot read a DM, so the poll, each vote, the event
and each answer are messages of the conversation. `poll` and `event` are
optional objects beside `content`, which still reads as a sentence for a
client that does not know them:

```text
"poll":  {"type":"poll","id":"<1-64 chars>","question":"…","options":[{"id":"<1-64>","text":"…"}, …],"max_choices":1,"ends_at":<unix s, optional>}
"poll":  {"type":"vote","poll_id":"<id>","option_ids":["<id>", …]}
"event": {"type":"event","id":"<1-64 chars>","title":"…","starts_at":<unix s>,"description":"…","ends_at":<unix s>,"location":"…"}
"event": {"type":"rsvp","event_id":"<id>","status":"going"|"maybe"|"not_going"}
```

A poll has at least two options with distinct ids and `max_choices` of at
least 1; an event's `description`, `ends_at` and `location` are optional. A
decoder drops an object that does not have this shape (and reads the
message as its `content`). The tally is the reader's: in one conversation, a
vote counts when its poll is there, its option ids are the poll's and
number at most `max_choices`, and it was sent before `ends_at`; a person's
latest vote (by `created_at`, then message id) replaces their earlier ones,
and an empty `option_ids` takes it back. An answer to an event counts the
same way. Who voted is the envelope's sender, which the signature proves.

A sticker rides the same way, with its bytes: a reader of a DM may share no
hub with the sticker's origin, and the hub cannot read the message to fetch
it ([stickers.md](stickers.md), "Stickers in a DM"). `sticker` is an
optional object beside `content`:

```text
"sticker": {"name":"…","mime":"image/webp","data_b64":"<standard base64>","sha256":"<64 lowercase hex>","origin_hub_url":"https://…","origin_hub_name":"…"}
```

`sha256` is the hash of the decoded `data_b64`, and `mime` starts with
`image/`. A decoder drops an object that lacks a field, whose
`origin_hub_url` is not `https://` or `http://`, or whose `data_b64`
decodes to more than 4 MiB (the highest `stickers_max_file_bytes` a hub
allows). A reader that finds the hash does not match the
bytes shows the message as its `content`. `origin_hub_url` and
`origin_hub_name` are what "Save to my collection" stores, so a reader can
later send the sticker on a hub through that hub's usual fetch from the
origin.

A device that could not open a message says so to its sender the same way:

```text
"unreadable": ["<message id>", …]
```

Between 1 and 50 ids of 1 to 64 characters; a decoder drops any other shape.
The sender's app marks those messages as not opened and hides the notice
itself. A client reads the message again first, with the sender's device list
asked anew and then from its other home hubs, each of which holds its own
copy, and sends at most one notice an hour in a conversation: two sides
that cannot open each other's messages would otherwise answer each other for
ever. It says nothing about a message that waits for the user to accept a key.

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

Signed by the controller key. `display_name` and `avatar` travel with the profile but are not signed.

```
prefix      : "wavvon/public-hub-profile/v2\0"
pubkey      : write_str     (the identity id)
control_seq : write_u64_le
issued_at   : write_u64_le
hub_count   : write_u32_le
per hub     : write_str(hub_url), write_str(hub_name), write_u64_le(joined_at)
```

**Test vector** `public_hub_profile`: PublicHubProfile, tag wavvon/public-hub-profile/v1: pubkey, issued_at (u64 LE), entry count (u32 LE), then per entry hub_url, hub_name, joined_at (u64 LE). display_name and avatar are not signed.

```
signing_bytes:
  776176766f6e2f7075626c69632d6875622d70726f66696c652f763200400000
  0064303461623233323734326262346162336131333638626434363135653465
  3664303232346162373161303136626166383532306133333263393737383733
  37010000000000000000f1536500000000020000001300000068747470733a2f
  2f6875622e6578616d706c650b0000004578616d706c6520487562805abb6400
  0000001500000068747470733a2f2f6f746865722e6578616d706c6505000000
  4f74686572c0a5076500000000

signature (controller):
  5bf85a2261377342abed5b993f99a3b61ef0b6876b56e3e05f9f7450e64ba9cc
  40686188bac3bf2699a5e82e908caea3c9c171ad972bc34a6c63218de227aa07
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
both (`created_at` within five minutes of its own clock: take the time from
`now` in `GET /info`, a device's clock may be off) and verifies against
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

## Identity backup file (`.wavvon-backup`)

Not a signed envelope, but a format the desktop shell and the SDKs must write
byte for byte ([identity-control-ux.md](identity-control-ux.md) §9). The file
is pretty-printed JSON:

```json
{
  "version": 1,
  "kdf": "argon2id",
  "kdf_params": { "m": 65536, "t": 3, "p": 1 },
  "salt": "<16 bytes, standard base64>",
  "nonce": "<12 bytes, standard base64>",
  "ciphertext": "<AES-256-GCM output, 16-byte tag appended, standard base64>"
}
```

Key = Argon2id v0x13 over the UTF-8 passphrase with `kdf_params` (`m` KiB,
`t` passes, `p` lanes), 32-byte output; no associated data. A reader takes
the cost from the file and refuses one above `m` 2^20, `t` 16 or `p` 16.

The plaintext is compact JSON with exactly these fields, in this order:

```json
{"label":"…","identity_id":"…","home_hubs":["https://…"]}
```

`identity_id` is the identity id (64 hex), `home_hubs` the home hub URLs the
user chose. Under identity control the file carries no key: importing it fills
in the recovery screen and restores nothing.

**Shared test vector**: passphrase `correct horse battery staple`, salt bytes
`00 01 … 0f`, nonce bytes `10 11 … 1b`, plaintext `label` `test-account`,
`identity_id` `a1` × 32, `home_hubs` `["https://hub.example"]`. The ciphertext
starts `Z09hWEMqmbrPQD9lNMlEFy9pan5h…`. Asserted by Wavvon-clients
`apps/desktop/src-tauri/src/backup.rs`, Wavvon-sdk-js `test/backup.test.ts` and
Wavvon-sdk-rust `src/backup.rs`.

---

## Version bump policy

The version tag is part of the signing bytes. Any change to the field layout
**must** use a new tag (e.g. `wavvon/subkey-cert/v2\0`) so old verifiers
reject the new format cleanly. Add the new version's vectors to
`identity/wire-vectors.json` in Wavvon-server, next to the old ones.
