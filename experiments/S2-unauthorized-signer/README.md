\# S2 — Unauthorized Signing Identity



\## Objective

Evaluate whether signature verification and signer identity

restrictions prevent an image signed by an unauthorized workflow.



\## Test Image



Repository:

ghcr.io/yusufcan65/container-security-lab



Unauthorized signer:

test-sign.yml



Image digest:

sha256:060a797910689f32bd5456703faea88eb18ea03eba7acf9836469dfefa14394a



\## Verification Levels



L1: Signature verification

L2: Authorized signer identity verification

L3: Signature, identity and provenance verification



\## Expected Behavior



L1: ACCEPT

L2: POLICY\_DENY

L3: POLICY\_DENY



\## Evidence



Kubernetes admission responses will be preserved separately

for each verification level.



\## Research Notes



The unauthorized workflow uses a valid signing identity, but

that identity does not match the authorized release workflow.

