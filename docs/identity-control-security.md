# Identity control: threat model and how others do it

> **Status (2026-12-18): decided, the user's direction; not built.** One of six pages, for
> [identity-control.md](identity-control.md) and
> [identity-recovery-guardians.md](identity-recovery-guardians.md). When built,
> [threat-model.md](threat-model.md) changes in the same commit: "Identity &
> trust roots", "Recovery", "Lost or stolen device" and "Master key compromise"
> are rewritten from §1 below.

## 1. Threats

| Threat | What the attacker gets | What stops or limits it |
|---|---|---|
| **Stolen phrase** | One factor. | Enough only when the user chose it as the lone guardian, or K = 1. Either way the wait runs and every device is told; the master cancels and regenerates the phrase. |
| **Stolen slave** | Reads and sends messages as the user, joins voice, until unlinked. Cannot link, unlink, change guardians, transfer, or cancel a recovery. | The master unlinks it (`RevocationEntry` v2); hubs refuse it at once and senders stop wrapping for it. |
| **Stolen master, unlocked** | Everything a master can do: unlink the user's slaves, change guardians, transfer control to the thief's device, cancel a recovery that has not proven every guardian. | **A recovery that proves every guardian cannot be cancelled**, when there are two or more and no single home hub could prove them all (2026-12-29): once a hub holds proofs for all of them, it refuses cancels, transfers, policy changes and home hub list changes until the request completes. A transfer or new guardians made first do not end it either: for 30 days every home hub accepts a recovery from the earlier policy with every guardian proven, and it wins over what came after ([identity-recovery-flow.md](identity-recovery-flow.md) §4). A recovery counts only under a policy the chain already carries. **Residual:** a holder of the master key who changes nothing can cancel each recovery, as often as it is opened, until one proves every guardian: with only K of them, or with guardians that never lock, the user cannot win. A user who no longer has every guardian, or who notices a change after 30 days, has lost the identity. A local lock on the controller key (OS keystore, PIN) is deferred ([identity-control-rollout.md](identity-control-rollout.md) §4). |
| **Lost master, no theft** | Nothing. | Slaves keep working. The user recovers with K guardians after the wait; nobody cancels. |
| **Two factors stolen together** (a password manager holding TOTP and passkey; a phone holding TOTP and the phrase photo) | K = 2 reached. | The wait and the notice to every device; the master cancels. The same-place warning told the user at setup. Lost if the master is also gone. |
| **Dishonest home hub** (any one of them, since each can run a recovery alone) | Every home hub holds every TOTP secret and makes its own admin decisions, so it can fake those kinds. It cannot fake a phrase, passkey or friend proof: peers re-check them. Running a recovery itself, it can skip the announcement to the other home hubs and the push, so the user's devices never hear of it and the master never cancels. | A policy in which one home hub can produce K proofs is **allowed, with a warning that names the hub** (2026-12-29). When a hub could prove every guardian the recovery never locks, so the master can cancel it for the whole wait, if it hears of it. With a factor only the user holds among the K, the hub cannot do it alone. **Residual:** a dishonest home hub **plus** one stolen user-held factor (or a friend fooled into approving) can take the identity silently once the wait it claims has passed. The user's devices learn of it only when the new head reaches them. The defence is the choice of home hubs. |
| **Hub hiding newer control records** | A client that has never seen the new head acts on the old one (for example a peer still wraps for a device unlinked by a recovery). | Clients keep the highest sequence seen and refuse rollback; they read every home hub they reach and take the chain the fork rule prefers; hubs forward higher heads to each other. A hub can delay the news, never undo it for a client that has it. |
| **Hub forging control records** | Nothing. | Transfers need the controller's signature, recoveries need the new controller's signature plus a home hub's vouch plus proofs peers can check; where one hub's own attestations reach K, that hub can recover the identity: the user was warned and accepted it. |
| **Spam of recovery requests** | Notices on the user's devices and the friends' devices. | At most 3 open requests under the current policy that passed a proof, and opening one is rate-limited per IP like a sign-in; friends are asked once per request; the user sees which factors were proven and can replace them. |
| **Old phrase or old controller key after a change** | Nothing. | The validity rule ([identity-control.md](identity-control.md) §4): what the head does not carry is dead. |

**Residual trust, stated plainly.** Every home hub can run a recovery alone
(answered 2026-12-18), so no single hub can block one: if hub A refuses, the
user goes to hub B. The other side of that coin is that every home hub is
trusted to announce a recovery it runs; one that does not, together with a
user-held factor it obtained, is the case above. More home hubs mean more
places to recover and more hubs to trust. This is the federated version of
"the provider can lock you out" turned around: no single provider can lock you
out, and each one you choose is one you rely on.

## 2. What changes in the existing threat model

- "A leaked phrase is the whole identity" ends: a phrase is one factor.
- "The way out is a new identity, carried over per hub" ends: the identity is
  kept; only the controller key and the devices change.
- New residual risk: the stolen unlocked master (above), narrowed by the
  uncancellable all-guardians recovery.
- New residual risk: with K equal to the number of guardians, and two or more of
  them, every recovery is uncancellable, so two stolen factors of a two-guardian
  policy take the identity after the wait. The setup screen says so.
- New residual risk (2026-12-29): a lone guardian, or guardians one home hub
  could all prove, never lock. Whoever has the stolen, unlocked master can cancel
  the owner's recovery again and again; whoever runs that hub, or holds that one
  factor, takes the identity unless the master cancels during the wait. The setup
  screen says both.
- New residual risk: a dishonest home hub plus one user-held factor (above).
- The vault rule gains its one-factor clause
  ([identity-recovery-flow.md](identity-recovery-flow.md) §2).

## 3. How others do it

| | Stable identifier | Device roles | Recovery when every device is lost | Who verifies | Delay and cancel | What contacts see |
|---|---|---|---|---|---|---|
| **Matrix** | `@user:server`, bound to the homeserver | All devices equal; cross-signing: a master key signs a self-signing key that signs each device | Secret Storage (4S): the cross-signing private keys and the key-backup key, encrypted under a recovery key or passphrase on the homeserver. Without it, the user resets cross-signing | The homeserver for the login (password or SSO); the recovery key for the keys | None | After a reset, a new cross-signing identity; verified contacts are warned |
| **Signal** | Phone number (usernames optional), one account identity key | **One primary** (a phone); linked devices are linked and relinked only from it, and are unlinked if the primary is not used for 30 days | Re-register the number by SMS; the PIN (kept in Secure Value Recovery) guards it when Registration Lock is on | Signal's servers (SMS, PIN in SVR) | Registration Lock expires after 7 days of inactivity | A safety-number change is often shown when a contact re-installs |
| **WhatsApp** | Phone number | **One primary**; companions are linked by it and logged out if it is unused for over 14 days | SMS re-registration; the two-step PIN is reset by email, or after a 7-day wait without one | WhatsApp's servers | 7 days when no email is set | A security-code change |
| **Argent** (smart-contract wallet) | The contract address; the owner key can be replaced | One owner key | Guardians (people, devices, or Argent's own service); at least half must approve | The contract | A security period (36 h on-chain, 48 h in newer flows) during which the owner cancels | The address does not change |
| **Safe{RecoveryHub}** | The Safe address | Signers | A recoverer (a person or a provider) proposes new signers through the Zodiac Delay Modifier | The module | Review window, default 28 days; only the Safe account can cancel | The address does not change |
| **Centralized** (for example Google) | Account name / email | All sessions equal | Recovery phone, email, recovery contacts, then manual review | The provider | Unusual requests are delayed; the provider decides | Nothing |

**What follows.** Wavvon takes the smart-contract wallets' separation of a
fixed identifier from a replaceable signing key (ERC-4337 makes the same split
for Ethereum accounts), Signal's and WhatsApp's single primary device that owns
linking, and Safe's rule that only the current owner can cancel during a review
window. It differs in two places. The verifier is whichever of the user's own home
hubs they go to, signing a vouch that anyone can check, instead of one company
or one chain. And the factors a peer can re-check (phrase, passkey, friend) are
re-checked by every peer, so a single dishonest hub cannot forge them, which a
centralized provider's word cannot offer.

## Sources

- Matrix: [Client-Server API, end-to-end encryption](https://spec.matrix.org/latest/client-server-api/#end-to-end-encryption); [MSC1756 cross-signing](https://github.com/matrix-org/matrix-spec-proposals/pull/1756); [MSC1946 secure server-side storage](https://github.com/matrix-org/matrix-spec-proposals/blob/main/proposals/1946-secure_server-side_storage.md)
- Signal: [Linked devices](https://support.signal.org/hc/en-us/articles/360007320551); [Signal PINs](https://signal.org/blog/signal-pins/); [Registration Lock](https://support.signal.org/hc/en-us/articles/360007059792); [Safety numbers](https://support.signal.org/hc/en-us/articles/360007060632); [Linked devices and Android tablets](https://signal.org/blog/linked-devices-and-android-tablets/)
- WhatsApp: [Linked devices](https://faq.whatsapp.com/647349420360876); [Resetting two-step verification](https://faq.whatsapp.com/1082491466048496/); [Multi-device engineering](https://engineering.fb.com/2021/07/14/security/whatsapp-multi-device/)
- Argent: [Guardians and recovery](https://support.argent.xyz/hc/en-us/articles/360008828238); [Off-chain recovery](https://argent.xyz/blog/off-chain-recovery)
- Safe: [Account recovery with Safe{RecoveryHub}](https://help.safe.global/en/articles/110656-account-recovery-with-safe-recoveryhub); [Introducing Safe{RecoveryHub}](https://safe.global/blog/introducing-saferecoveryhub-a-new-crypto-wallet-recovery-ecosystem)
- Account abstraction: [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337); V. Buterin, [Why we need wide adoption of social recovery wallets](https://vitalik.eth.limo/general/2021/01/11/recovery.html)
- Google: [Set up recovery options](https://support.google.com/accounts/answer/183723); [Why your account recovery request is delayed](https://support.google.com/accounts/answer/9412469)
- Standards: [RFC 6238 (TOTP)](https://www.rfc-editor.org/rfc/rfc6238); [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/)
