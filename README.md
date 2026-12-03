# GRC Engineering — Evidence as Code

Signed, verifiable compliance evidence from Infrastructure as Code — not screenshots in a shared drive.

## Hiring-manager summary

1. **Control problem:** Audit evidence is usually screenshots and PDFs that cannot be replayed, hashed, or proven untampered.
2. **Evidence a reviewer can replay:** Terraform modules for a compliant S3 pattern and an Object Lock evidence vault, plus a capture script that hashes plan/state/commit metadata into a versioned bundle.
3. **Outcome:** A lab pipeline that turns a deployment into immutable audit evidence with SHA-256 manifests — the pattern Chainguard-style governance and trust roles expect to see public.

## What lives here

| Path | Purpose |
| --- | --- |
| `terraform/primitives/compliant-s3/` | Declarative S3 baseline: encryption, versioning, public-access block, logging, required tags |
| `terraform/primitives/evidence-vault/` | S3 Object Lock vault for retention-locked evidence packages |
| `scripts/capture-evidence.sh` | Captures plan/state/commit/version, hashes artifacts, uploads a versioned bundle |
| `evidence/lab-2-5/` | Lab write-up + synthetic receipt showing the replay shape |
| `evidence/samples/` | Redacted sample manifest a reviewer can open without AWS credentials |
| `week1-grc/` | Early OPA/Rego policy check against a compliant S3 plan |

## Security note

Live Terraform state, plan binaries, and raw `plan.json` / `state.json` captures are **not** committed. They can contain AWS ARNs and account-scoped resource IDs. Re-run the lab locally to regenerate evidence; do not paste real account output into git.

If you previously cloned this repo before the cleanup, delete the old clone and pull a fresh copy of `main`.

## Replay the lab (local)

```bash
# 1. Apply the evidence vault (Object Lock requires a clean bucket create)
cd terraform/primitives/evidence-vault
terraform init
terraform apply

# 2. Apply the compliant-s3 primitive in a disposable lab account
cd ../compliant-s3
terraform init
terraform plan -out=tfplan
terraform apply tfplan

# 3. Capture hashed evidence into the vault
../../scripts/capture-evidence.sh \
  --workspace . \
  --run-id "lab-$(date -u +%Y%m%dT%H%M%SZ)" \
  --vault "<your-evidence-vault-bucket>"
```

## Stack

Terraform · AWS S3 (Object Lock) · bash evidence capture · OPA/Rego (week 1)

## Related public work

- [AeroTrust AI Governance](https://github.com/korvuswraith/aerotrust-ai-governance) — deterministic AI use-case risk triage that blocks production without evidence + a named human approver
- Portfolio: [yehoshua.dev](https://yehoshua.dev)

This repository is a portfolio lab, not production compliance advice.
