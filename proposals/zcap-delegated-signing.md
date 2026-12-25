# Proposal: Delegated signing for CAWG identity assertions using ZCAP

| | |
|---|---|
| **Status** | Draft for discussion; not approved by CAWG |
| **Date** | 25 December 2026 |
| **Target** | [CAWG Identity Assertion 1.4](https://cawg.io/identity/1.4/), as a future minor version (written here as 1.5) |
| **Builds on** | [Authorization Capabilities (ZCAP) v0.4.0](https://w3c-ccg.github.io/zcap-spec/v0.4.0/) |

## 1. Summary

A person with a verified CAWG identity should be able to let an agent, human or AI, sign on their behalf without sharing an account or a private key.
This proposal lets the person sign a ZCAP that names the agent, the role it may claim, and when the permission ends.
The proof travels inside the file, so a validator can show “Alice, via Example Editing Agent.”

There are two routes:

- **Route A, aggregator:** an identity claims aggregator checks the delegation and issues an identity claims aggregation (ICA) credential containing the proof.
- **Route B, holder-signed:** a person signs with their own W3C credential, or an agent signs for them, without an aggregator taking part in each signature.

Identity and permission stay separate: the credential says who Alice is, and the ZCAP says what the agent may do for her.

## 2. Problem

Identity Assertion 1.4 defines no way to prove that one actor may sign for another.
Section 8.1.1 also says that ICA does not let a named actor sign directly with their own credential, and that this may be added later.
Today an agent must either sign as itself, which loses the link to the person, or use the person’s account, which hides the agent.

### Goals

- Keep the person as the named actor and always disclose the agent.
- Limit each delegation by role and time, and allow it to be revoked.
- Make the delegation checkable from the file, including after it expires.
- Support people who have only a social login.

### Non-goals

- Changing the X.509 signature type (`cawg.x509.cose`).
- Proving that the person reviewed or approved a particular asset.
- Transferring copyright or any other legal right.

## 3. Terms

- **Principal:** the named actor who grants the permission.
- **Agent:** the human, organization, or software that signs on the principal’s behalf.
- **Delegation:** a ZCAP signed by the principal that names the agent as `controller`.
- **Invocation:** an object signed by the agent that uses the delegation for one `signer_payload`.
- **Signing time:** the time in a validated RFC 3161 time stamp on the identity assertion’s COSE signature.

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as described in BCP 14 when they appear in capitals.

## 4. How it works

```mermaid
sequenceDiagram
    participant P as Alice (wallet)
    participant G as Agent
    participant I as Aggregator
    participant V as Validator
    P->>I: Log in, verify accounts, prove control of DID
    P->>G: Signed ZCAP
    G->>G: Build signer_payload
    G->>I: Signed invocation containing the ZCAP
    I->>I: Check proof, role, expiry, and revocation
    I->>G: Time-stamped ICA credential with evidence
    G->>V: File with C2PA Manifest
    V->>V: Validate ICA as today, then the delegation
```

## 5. Delegation profile

ZCAP v0.4.0 is a pre-1.0 community draft and leaves its verification algorithms incomplete.
CAWG should therefore pin this profile rather than reference ZCAP as a whole.

### 5.1. Identifiers and cryptography

- The principal and agent MUST each be identified by a DID.
- Implementations MUST support `did:key` with Ed25519 keys and the `eddsa-jcs-2022` cryptosuite.
- Other DID methods and cryptosuites MAY be added by later versions.
- An agent SHOULD use a different DID for each principal, to limit tracking across files.

`did:key` is the baseline because it can be verified offline years later.
It cannot be rotated: replacing a lost key means creating a new DID and verifying the account again.

### 5.2. Root capability

The `invocationTarget` is the principal’s DID.
The root capability is not embedded; every verifier derives it as follows:

- `id` is `urn:zcap:root:` followed by the percent-encoded DID.
- `invocationTarget` and `controller` are both the DID.

Only the holder of the principal’s key can therefore issue the first delegation.
The root says nothing about who the principal is; that comes from the identity credential.

### 5.3. Delegated capability

| Property | Requirement |
|---|---|
| `@context` | MUST begin with `https://w3id.org/zcap/v1` |
| `id` | MUST be a unique `urn:uuid:` value |
| `parentCapability` | MUST be the derived root capability ID |
| `controller` | MUST be exactly one agent DID |
| `invocationTarget` | MUST equal the principal’s DID, with no suffix |
| `allowedAction` | MUST be a non-empty array of CAWG role labels |
| `expires` | MUST be present and within the limits in section 5.5 |
| `caveat` | MUST contain the two caveats in section 5.4 |
| `proof` | MUST be one `capabilityDelegation` proof by the principal, with `created` and a `capabilityChain` containing only the root ID |

An example follows.
Its proof was generated with a throwaway key and can be verified.

```json
{
  "@context": [
    "https://w3id.org/zcap/v1",
    "https://w3id.org/security/data-integrity/v2",
    "https://cawg.io/identity/1.5/delegation/context/"
  ],
  "id": "urn:uuid:7c1e3b1a-52a4-4f0e-9a57-0d6f3f1b2c84",
  "parentCapability": "urn:zcap:root:did%3Akey%3Az6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk",
  "controller": "did:key:z6Mkqqf7AZAkjeEhnSo2YNNqeYhmyd4ULF9DAiCZqtsKz89j",
  "invocationTarget": "did:key:z6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk",
  "allowedAction": [
    "cawg.editor"
  ],
  "expires": "2027-01-11T09:00:00Z",
  "caveat": [
    {
      "type": "CawgDelegatePolicy",
      "delegateType": "cawg.ai_agent",
      "delegateName": "Example Editing Agent"
    },
    {
      "type": "CawgDelegationStatus",
      "statusPurpose": "revocation",
      "statusListIndex": "48213",
      "statusListCredential": "https://wallet.example/status/7"
    }
  ],
  "proof": {
    "@context": [
      "https://w3id.org/zcap/v1",
      "https://w3id.org/security/data-integrity/v2",
      "https://cawg.io/identity/1.5/delegation/context/"
    ],
    "type": "DataIntegrityProof",
    "cryptosuite": "eddsa-jcs-2022",
    "created": "2027-01-05T09:00:00Z",
    "proofPurpose": "capabilityDelegation",
    "capabilityChain": [
      "urn:zcap:root:did%3Akey%3Az6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk"
    ],
    "verificationMethod": "did:key:z6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk#z6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk",
    "proofValue": "zjQnK3F72qGVMyhFmdLDh3fiV99GFQo2yVerGpT4guAGQUBBCtBdLxPEfrgvmRoGR38g6mgu3ohh7XYRJcZTnqQj"
  }
}
```

### 5.4. Caveats

ZCAP leaves the meaning of caveats to their types.
Verifiers MUST reject any delegation that contains a caveat type they do not recognize.

- **`CawgDelegatePolicy`** records the principal’s description of the agent.
  `delegateType` MUST be `cawg.human`, `cawg.organization`, or `cawg.ai_agent`; `delegateName` is display text.
- **`CawgDelegationStatus`** points to an entry in a [W3C Bitstring Status List](https://www.w3.org/TR/vc-bitstring-status-list/).
  Its other properties have the same meaning as in a `BitstringStatusListEntry`.

These descriptions are claims by the principal, not verified facts.
An aggregator that has verified the agent MAY say so separately (see section 6.1).

### 5.5. Limits

| Rule | Proposed value |
|---|---|
| Maximum lifetime, `cawg.ai_agent` | 7 days |
| Maximum lifetime, other agents | 90 days |
| Sub-delegation | Not allowed in this version |
| Roles per assertion | One |

Lifetime is measured from the delegation proof’s `created` value to `expires`.
The 7-day value is a starting point for working group discussion.
The 90-day value follows ZCAP’s recommendation that expiry be no more than three months away.

### 5.6. Invocation

The agent signs an object containing the JSON form of `signer_payload`, converted as described in section 8.1.2.6 of the Identity Assertion specification.

- `signer_payload.role` MUST contain exactly one role.
- `capabilityAction` MUST equal that role and MUST appear in `allowedAction`.
- `capability` MUST contain the complete delegation.
- The proof MUST be made by the delegation’s `controller`.

```json
{
  "@context": [
    "https://w3id.org/zcap/v1",
    "https://w3id.org/security/data-integrity/v2",
    "https://cawg.io/identity/1.5/delegation/context/"
  ],
  "id": "urn:uuid:3f0c6d52-6c0e-4e39-8f0b-6b2f1f6b7d10",
  "type": "CawgSignerPayloadInvocation",
  "c2paAsset": {
    "referenced_assertions": [
      {
        "url": "self#jumbf=c2pa/urn:uuid:F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4/c2pa.assertions/c2pa.hash.data",
        "hash": "U9Gyz05tmpftkoEYP6XYNsMnUbnS/KcktAg2vv7n1n8="
      }
    ],
    "sig_type": "cawg.identity_claims_aggregation",
    "role": [
      "cawg.editor"
    ]
  },
  "proof": {
    "@context": [
      "https://w3id.org/zcap/v1",
      "https://w3id.org/security/data-integrity/v2",
      "https://cawg.io/identity/1.5/delegation/context/"
    ],
    "type": "DataIntegrityProof",
    "cryptosuite": "eddsa-jcs-2022",
    "created": "2027-01-06T14:30:00Z",
    "proofPurpose": "capabilityInvocation",
    "invocationTarget": "did:key:z6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk",
    "capabilityAction": "cawg.editor",
    "capability": "<<the complete delegated capability shown above>>",
    "verificationMethod": "did:key:z6Mkqqf7AZAkjeEhnSo2YNNqeYhmyd4ULF9DAiCZqtsKz89j#z6Mkqqf7AZAkjeEhnSo2YNNqeYhmyd4ULF9DAiCZqtsKz89j",
    "proofValue": "z5siqYaGmze3vFW6bZoGLgQEi9Y8XqreokLfN1XjavMBUY4PpAFdhwGgsouTtYWQzSsG7BusjTfNaZnjoaowUj9kj"
  }
}
```

The hard binding in `referenced_assertions` ties the invocation to one asset, so it cannot be reused for another.
The invocation MUST NOT be stored in an assertion that `referenced_assertions` lists, because each would then need to contain the other’s hash.

## 6. Route A: Identity claims aggregator

### 6.1. Issuance

Before accepting delegations, the aggregator MUST have the principal prove control of their DID in the same authenticated session used to verify, or log in to, their account.

For each request, the aggregator MUST:

1. Validate the delegation and invocation as described in section 8.
2. Confirm that the principal’s DID is bound to the account whose identities it will assert.
3. Retrieve the current status list and confirm that the delegation is not revoked.
4. Issue an ICA credential with `credentialSubject.id` set to the principal’s DID and the invocation in `evidence`.
5. Include a trusted time stamp in the COSE signature.

It MUST refuse the request if any step fails.
It MUST NOT issue a credential that omits the evidence when it knows an agent made the request.

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://cawg.io/identity/1.1/ica/context/",
    "https://cawg.io/identity/1.5/delegation/context/"
  ],
  "type": [
    "VerifiableCredential",
    "IdentityClaimsAggregationCredential"
  ],
  "issuer": "did:web:aggregator.example",
  "validFrom": "2027-01-06T14:30:02Z",
  "credentialSubject": {
    "id": "did:key:z6MksX4de3mvctF6PV8mivFUDNCqDDJVPA3LniKUJvMK5wHk",
    "verifiedIdentities": [
      {
        "type": "cawg.social_media",
        "name": "Alice",
        "username": "alice",
        "uri": "https://social.example/alice",
        "provider": {
          "id": "https://social.example",
          "name": "Example Social"
        },
        "verifiedAt": "2027-01-04T10:00:00Z"
      }
    ],
    "c2paAsset": {
      "referenced_assertions": [
        {
          "url": "self#jumbf=c2pa/urn:uuid:F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4/c2pa.assertions/c2pa.hash.data",
          "hash": "U9Gyz05tmpftkoEYP6XYNsMnUbnS/KcktAg2vv7n1n8="
        }
      ],
      "sig_type": "cawg.identity_claims_aggregation",
      "role": [
        "cawg.editor"
      ]
    }
  },
  "evidence": [
    {
      "type": [
        "CawgDelegationEvidence"
      ],
      "invocation": "<<the complete invocation shown above>>"
    }
  ]
}
```

The aggregator MAY add `delegateVerification` to the evidence object, containing entries in the same format as `verifiedIdentities`, if it has verified the agent.

W3C credentials allow `evidence`, and the ICA schema does not prohibit it.
The delegation JSON-LD context SHOULD define `invocation` as a JSON literal (`"@type": "@json"`), which avoids conflicts between the credential and ZCAP contexts.

### 6.2. What the aggregator attests

Section 8.1.1.3 currently says that the named actor presented the asset to the aggregator.
That would be untrue for a delegated assertion, so it needs this alternative:

> An agent holding a valid delegation from this named actor has presented the C2PA asset to this service and has claimed, on the named actor’s behalf, a role in its production.

## 7. Route B: Holder-signed W3C credential

This route serves a principal signing directly and an agent signing for them.

**Overlap with open work.**
Two open pull requests on the Identity Assertion specification, [#252](https://github.com/decentralized-identity/cawg-identity-assertion/pull/252) and its follow-up [#303](https://github.com/decentralized-identity/cawg-identity-assertion/pull/303), already propose W3C credentials and presentations as a signature type, `cawg.verifiable_credential_binding`.
As drafted in #303, they cover a principal who signs directly.
They do not cover an agent: `holder` must match the subject of every enclosed credential, so a presentation signed by an agent fails with `cawg.vcb.holder_subject_mismatch`.

If that work is adopted, Route B SHOULD extend it rather than add another `sig_type`.
The extension would need to:

- allow `holder` to differ from the credential subject when valid delegation evidence links the two;
- define where the presentation carries `delegationEvidence` and `statusEvidence`; and
- require a trusted time stamp for delegated presentations.

The rest of this section describes a standalone version, provisionally `cawg.w3c.holder_presentation`, to show what the route needs.

### 7.1. Reusable identity credential

A trusted issuer gives the principal a credential of type `CawgIdentityCredential`.
It has `credentialSubject.id` and `verifiedIdentities`, as ICA does, but no `c2paAsset`, so it can be reused.
It MUST include a `credentialStatus` entry that uses a Bitstring Status List.

### 7.2. Signature content

The `signature` field is a tagged `COSE_Sign1` structure whose payload is a W3C verifiable presentation, secured as described in [Securing Verifiable Credentials using JOSE and COSE](https://www.w3.org/TR/vc-jose-cose/).
The presentation contains:

| Property | Content |
|---|---|
| `holder` | DID of the signer: the principal, or the agent if delegated |
| `verifiableCredential` | The principal’s `CawgIdentityCredential`, secured by its issuer |
| `c2paAsset` | JSON form of `signer_payload` |
| `delegationEvidence` | The invocation; REQUIRED if `holder` is not the principal |
| `statusEvidence` | Signed status list credentials for the identity credential and, if used, the delegation |

The `holder`’s key MUST create the COSE signature, which MUST include a trusted time stamp.

### 7.3. Embedded status

No aggregator checks revocation at signing time on this route, so the file has to carry the evidence.
Each embedded status list credential MUST:

- be signed by the identity credential’s issuer or by a status service the validator trusts; and
- have a `validFrom` no later than the signing time and no more than 24 hours before it.

## 8. Validation

### 8.1. Steps

A validator first validates the identity assertion as it does today.
If delegation evidence is present, it MUST then:

1. Verify the invocation proof and confirm that its key belongs to the delegation’s `controller`.
2. Confirm that the invocation’s `c2paAsset` matches the assertion’s `signer_payload`.
3. Derive the root capability from `invocationTarget` and verify the delegation proof against the principal’s key.
4. Confirm that the principal’s DID equals `credentialSubject.id` in the identity credential.
5. Check the role, caveats, lifetime, and single-delegation rule in section 5.
6. Confirm that delegation `created` ≤ invocation `created` ≤ signing time < `expires`.
7. For Route B, verify the embedded status evidence. For Route A, rely on the aggregator’s check at issuance.

For Route B, the validator MUST also verify the presentation, the identity credential, and its issuer’s trust status.

Expiry is checked against the signing time, not the current time.
A file therefore stays valid after its delegation expires.

### 8.2. Status codes

| Code | Result | Meaning |
|---|---|---|
| `cawg.delegation.validated` | Success | The delegation and invocation are valid |
| `cawg.delegation.malformed` | Failure | Required content is missing or invalid |
| `cawg.delegation.unsupported` | Failure | A DID method, cryptosuite, or caveat is not supported |
| `cawg.delegation.proof_invalid` | Failure | A delegation or invocation proof does not verify |
| `cawg.delegation.principal_mismatch` | Failure | The delegator is not the credential subject |
| `cawg.delegation.asset_mismatch` | Failure | The invocation is for a different `signer_payload` |
| `cawg.delegation.action_not_allowed` | Failure | The role was not delegated |
| `cawg.delegation.expired` | Failure | The signing time or lifetime is out of range |
| `cawg.delegation.revoked` | Failure | The delegation was revoked at the signing time |
| `cawg.delegation.status_missing` | Failure | Required status evidence is missing, stale, or untrusted |
| `cawg.delegation.time_stamp_missing` | Failure | No trusted time stamp is available |

If any failure code is issued, the validator MUST NOT report the assertion as trusted or present the principal as having authorized it.

### 8.3. Display

A user interface that shows a delegated assertion MUST:

- show both parties, for example “Alice, via Example Editing Agent (AI)”;
- not suggest that the principal personally signed or reviewed the asset; and
- mark the agent’s name and type as unverified unless a trusted issuer verified them.

## 9. Web wallet

*This section is non-normative.*

A web wallet can serve people who have only a social login:

1. The person logs in to the aggregator with their social account.
2. The wallet creates an Ed25519 key and its `did:key` identifier.
3. The wallet signs a one-time challenge, and the aggregator binds the DID to the verified account.
4. To delegate, the wallet shows the agent, role, and end date, and signs after the person approves.
5. The wallet lists active delegations and offers a revoke button that updates the status list.

A passkey cannot create the ZCAP proof directly, because WebAuthn signs its own data structure.
There are two practical ways to hold the signing key:

| Option | Benefit | Drawback |
|---|---|---|
| Encrypt the key in the browser, unlocked through the [WebAuthn PRF extension](https://www.w3.org/TR/webauthn-3/) | The operator never stores a usable key | PRF support varies, and malicious wallet code could still misuse the key |
| Keep the key in a server-side hardware security module and require a passkey approval | Works widely, with easier recovery | The operator could technically sign as the person |

If a key is lost, the person verifies their account again, binds a new DID, and revokes old delegations.
Because the social account controls recovery, someone who takes over that account could bind their own key.
Wallets and aggregators should therefore notify the person and consider a waiting period before a new key can delegate.

## 10. Security and privacy

- **Agent key theft:** an attacker can sign any asset within the delegated role until expiry or revocation. Short lifetimes limit this but do not prevent it.
- **Principal key theft:** an attacker can create delegations. The aggregator must unbind the DID and should revoke affected ICA credentials.
- **Dishonest aggregator:** embedded evidence shows that the principal’s key signed the delegation, but the validator still trusts the aggregator to have bound that key to the right person, checked revocation, and disclosed the agent.
- **Copied delegation:** a ZCAP taken from a file is useless without the agent’s private key.
- **Later revocation:** revoking a delegation stops future use. It does not invalidate assertions already signed, because the delegation was valid at the time.
- **Public disclosure:** anyone with the file can see the principal’s and agent’s DIDs, the agent’s name, the role, and the dates. The wallet should say so before the person approves. On Route B, the full identity credential is also public.
- **Status lookups:** validators should not have to contact the status service, which could reveal which files are being checked.

## 11. Compatibility

**Route A keeps the existing `sig_type`, `cawg.identity_claims_aggregation`.**
The `sig_type` value tells a validator how to check the signature, and that does not change: it is still an ICA credential signed by the aggregator, with the delegation as added evidence.

The known limitation is that a 1.4 validator should accept the credential but ignore the evidence, so it would show Alice without the agent.
The evidence stays in the file, so updated validators can show the agent.
A new `sig_type` would avoid this, but 1.4 validators could not validate the identity at all.

**Route B needs a `sig_type` that 1.4 does not have**, either the one proposed in [#252](https://github.com/decentralized-identity/cawg-identity-assertion/pull/252) or a new one, because the signature comes from the principal’s or agent’s own key and contains a W3C presentation, which existing validators have no rules for checking.
A 1.4 validator reports `cawg.identity.sig_type.unknown`, so nothing is misattributed.

**File size:** the evidence in this document’s example adds about 2,500 bytes before encoding.
Generators need to allow for this when sizing placeholder assertions.

**Possible deprecation of ICA:** #303 lists deprecating ICA as an open question.
The delegation profile in section 5 does not depend on ICA, so it could be carried by another credential type if that happens.

**Existing schema problems:** two issues in the [published ICA schema for VC 2.0](https://cawg.io/identity/1.1/ica/schema/vc2.0/) should be fixed first.
[#287](https://github.com/decentralized-identity/cawg-identity-assertion/pull/287) proposes fixes for both, and [#292](https://github.com/decentralized-identity/cawg-identity-assertion/pull/292) for the first only:

- It refers to `#/definitions/…`, but its definitions are under `$defs`, so the references do not resolve.
- It defines `role` as a single string, while the specification requires an array.

## 12. Changes to the Identity Assertion specification

| Section | Change |
|---|---|
| 3.3 | Add the terms in section 3 |
| 7.2 | Add the `cawg.delegation.*` status codes |
| 8 (new subsection) | Add the delegation profile and its validation |
| 8.1.1.3 | Add the wording for delegated assertions |
| 8.1.2 | Define `CawgDelegationEvidence` and when `credentialSubject.id` is required |
| 8.1.4 | Require a time stamp for delegated assertions |
| 8 (new subsection) | Add delegation to `cawg.verifiable_credential_binding` if #252 is adopted; otherwise add `cawg.w3c.holder_presentation` |
| 9.3 | Add a trust scenario for a delegated agent |
| 9.4 | Add the threats in section 10 |
| 10 | Add the display rules |

New JSON-LD context and schema files are also needed.
The `https://cawg.io/identity/1.5/delegation/context/` URL used in the examples is a placeholder and does not exist yet.
This proposal requires no change to the CAWG certificate policy.

Suggested order: fix the ICA schema, publish the delegation profile with Route A, then add Route B once the direction of #252 and #303 is settled.

## 13. Open questions

1. **Are the lifetime limits right?** An agent that runs continuously would need its delegation renewed every 7 days.
2. **Should a person be able to require approval for each asset?** This draft authorizes a role, not individual assets.
3. **Who may run status services for Route B, and how do validators decide to trust them?**
4. **Is 24 hours the right limit for embedded status?**
5. **Should CAWG depend on a pre-1.0 ZCAP draft?** The alternative is to copy the needed rules into the CAWG specification.
6. **Is sub-delegation needed,** for example from an agency to its staff?
7. **Should Route B extend the work in #252 and #303?** This draft recommends that it does.
