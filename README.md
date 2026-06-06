# SMB Security Research

> 🛡️ Research repository for evaluating open-source security & privacy tools before committing to a cloud migration. Tracking encryption, PII detection, GDPR/CCPA compliance, and secrets management solutions for small business use cases.

## Why This Repo Exists

As a small business owner preparing for cloud migration, protecting sensitive customer data is non-negotiable. This repo documents my evaluation of the best open-source tools available — before I commit to any cloud provider or migration path.

---

## 🏆 Top Tools Evaluated

### 1. Microsoft Presidio — PII Detection & Anonymization

| Attribute | Detail |
|-----------|--------|
| **Repo** | [microsoft/presidio](https://github.com/microsoft/presidio) |
| **Stars** | ⭐ 8,468 |
| **Language** | Python |
| **License** | MIT |
| **Last Activity** | May 26, 2026 (active — new recognizers added regularly) |

**What it does:** Context-aware, pluggable PII detection and anonymization for text, images, and structured data. Supports NLP, regex, rule-based logic, and checksum recognizers across multiple languages.

**Key features for SMBs:**
- Detects credit card numbers, names, SSNs, phone numbers, financial data, and more
- Runs locally via Python/Docker, or scales to Kubernetes
- Customizable recognizers — you can add your own PII entity types
- Image redaction module (including DICOM medical images)
- MIT license = no cost, full commercial use

**Cloud compatibility:** Presidio ships with Docker/Kubernetes deployment configs. Azure OpenAI integration is actively being developed (PR #1801). Works well in cloud-native pipelines.

**Issue tracker notes:** No specific "small business" discussions, but the project is very approachable — pip install, Docker, or Kubernetes. The community is active and welcoming.

**SMB verdict:** ✅ **Strong fit.** Low barrier to entry, free, and covers the core PII detection need. Start with `pip install presidio-analyzer` and grow into Docker/Kubernetes as you migrate.

---

### 2. HashiCorp Vault — Secrets Management & Encryption-as-a-Service

| Attribute | Detail |
|-----------|--------|
| **Repo** | [hashicorp/vault](https://github.com/hashicorp/vault) |
| **Stars** | ⭐ 35,736 |
| **Language** | Go |
| **License** | BSL-1.1 (source-available; free for non-production, enterprise features require paid license) |
| **Last Activity** | Continuously updated |

**What it does:** Industry-standard tool for secrets management, encryption-as-a-service, and privileged access management. Stores, rotates, and revokes API keys, passwords, certificates, and more.

**Key features for SMBs:**
- **Secure secret storage** — encrypts data before writing to persistent storage
- **Dynamic secrets** — generates on-demand credentials for AWS, SQL, etc. with automatic revocation
- **Encryption-as-a-service** — encrypt/decrypt data without storing it (perfect for cloud apps)
- **Audit logging** — detailed record of who accessed what
- **Auto-unseal** — cloud KMS integration (AWS, GCP, Azure) for hands-off operations

**Cloud compatibility:** Extremely cloud-friendly. Native integrations with AWS KMS, GCP KMS, Azure Key Vault, and Alibaba Cloud. Kubernetes deployment via Helm chart is standard. Issue #31727 tracks AWS European Sovereign Cloud support — they're actively keeping up with new cloud regions.

**Issue tracker notes:** 
- 1,438+ issues mentioning SMB/startup concerns — mostly about resource footprint
- Issue #25515: Request for smaller distroless Docker image (lower attack surface = good for SMBs)
- Issue #31712: GCS backend memory concern (14GB RAM for 290MB storage) — watch this if you're on GCP
- Issue #16419: Auto-unseal in HA mode — important for uptime

**SMB verdict:** ⚠️ **Powerful but complex.** Vault is enterprise-grade. For a small business, the learning curve is steep and the BSL-1.1 license has restrictions. Consider starting with the free tier and evaluating whether you need the enterprise features. If you're already using a cloud provider, their built-in secrets manager (AWS Secrets Manager, etc.) might be simpler to start with — but Vault gives you vendor-neutral, portable secrets.

---

### 3. age — Simple, Modern File Encryption

| Attribute | Detail |
|-----------|--------|
| **Repo** | [FiloSottile/age](https://github.com/FiloSottile/age) |
| **Stars** | ⭐ 22,505 |
| **Language** | Go |
| **License** | BSD-3-Clause |
| **Last Activity** | Active — post-quantum support added in v1.3.0+ |

**What it does:** A simple, modern, and secure file encryption tool with small explicit keys, no config options, and UNIX-style composability. Think of it as "GPG, but actually simple."

**Key features for SMBs:**
- **No configuration** — just generate a key and encrypt. Zero learning curve.
- **Post-quantum support** — hybrid ML-KEM keys built in (future-proof your encryption)
- **SSH key compatibility** — encrypt to SSH public keys (including GitHub user keys!)
- **Passphrase mode** — for simple sharing without key management
- **Multiple recipients** — encrypt one file for multiple team members
- **age-inspect** — verify encryption metadata without decrypting
- Available on every OS via native package managers (brew, apt, dnf, winget, etc.)

**Cloud compatibility:** age is a CLI tool — it works everywhere. Combined with SOPS (see below), it becomes a cloud-ready secrets encryption solution. It encrypts files locally before they go anywhere.

**Issue tracker notes:** Issue #136 discusses re-encrypting files for new recipients (useful when team members change). Issue #366 covers password-protecting keys. No specific cloud issues — because it's a local tool that's inherently cloud-compatible.

**SMB verdict:** ✅ **Excellent fit.** This is the simplest encryption tool you can adopt. Use it to encrypt backup files, customer data exports, and configuration files before uploading to cloud storage. BSD-3-Clause license = fully free. Post-quantum support = future-proof.

---

### 4. SOPS (Secrets OPerationS) — Encrypted File Editor for Cloud Secrets

| Attribute | Detail |
|-----------|--------|
| **Repo** | [getsops/sops](https://github.com/getsops/sops) |
| **Stars** | ⭐ 22,016 |
| **Language** | Go |
| **License** | MPL-2.0 |
| **Last Activity** | June 4, 2026 (very active) |
| **CNCF Status** | Sandbox project 🏖️ |

**What it does:** Editor of encrypted files that supports YAML, JSON, ENV, INI, and BINARY formats. Encrypts with AWS KMS, GCP KMS, Azure Key Vault, HuaweiCloud KMS, age, and PGP. Only encrypts the *values* — keys remain readable so you can diff and manage encrypted configs.

**Key features for SMBs:**
- **Cloud KMS integration** — works with AWS KMS, GCP KMS, Azure Key Vault out of the box
- **age backend** — can use age keys instead of cloud KMS (free, no cloud account needed!)
- **Format-aware encryption** — encrypts values but leaves keys visible (you can still `git diff`)
- **Multiple key sources** — use age + cloud KMS together for redundancy
- **Key rotation** — easily rotate encryption keys
- **Shamir secret sharing** — split a master key across multiple people

**Cloud compatibility:** This is *designed* for cloud. Active PRs adding Tencent Cloud KMS (#2032, #1984) and Alibaba Cloud KMS (#2148). Issue #2170 requests KMIP provider for generic KMS support. Issue #2179 tracks adding context.Context for better KMS timeout handling. SOPS is how you manage encrypted secrets in cloud-native workflows.

**Issue tracker notes:** Very active cloud development. 604+ issues/PRs referencing AWS, Azure, or GCP. The community is expanding cloud provider support rapidly.

**SMB verdict:** ✅ **Perfect fit for cloud migration.** SOPS + age is the ideal combo for an SMB: use age keys for free local encryption, and add cloud KMS when you migrate. Start with `sops --age` and transition to cloud KMS later. MPL-2.0 license = free for commercial use.

---

### 5. Privado — GDPR/CCPA Compliance & Data Flow Scanner

| Attribute | Detail |
|-----------|--------|
| **Repo** | [Privado-Inc/privado](https://github.com/Privado-Inc/privado) |
| **Stars** | ⭐ 643 |
| **Language** | Python |
| **License** | LGPL-3.0 |
| **Last Activity** | Maintained but less frequent updates recently |

**What it does:** Open-source static code analysis tool to discover data flows in your codebase. Detects 110+ personal data elements and maps flows from collection points to sinks (third parties, databases, logs, APIs).

**Key features for SMBs:**
- **110+ PII data elements** detected automatically
- **Data flow mapping** — visualizes where customer data goes in your code
- **GDPR/CCPA reports** — generates RoPA (Record of Processing Activity) and Data Safety reports
- **Runs locally** — your code never leaves your machine
- **CI/CD integration** — scan on every commit
- **Java & Python** support (GA); JS/TS coming soon

**Cloud compatibility:** Scans are local, but results can sync to Privado Cloud Dashboard for visualization. Issue #579 reports Docker image pull failures — something to watch. Issue #277 tracks cloud UI improvements.

**Issue tracker notes:** Issue #50 flags that storing scan results inside the repo itself is problematic (a concern for cloud-hosted repos). Issue #47 notes that code excerpts appear in scan results (privacy consideration). No specific small business discussions, but the tool is designed for developers who need compliance visibility.

**SMB verdict:** ⚠️ **Good for compliance audits, but watch maturity.** Privado is excellent for understanding where customer data flows in your code — critical for GDPR/CCPA. However, it's smaller (643 stars), less frequently updated, and only covers Java/Python right now. LGPL-3.0 license has some restrictions. Use it for one-time compliance audits before migration, but monitor its trajectory.

---

## 📋 Recommended Adoption Roadmap for SMBs

| Phase | Tool | Action | Cost |
|-------|------|--------|------|
| **Phase 1: Pre-migration (now)** | `age` | Encrypt all local backup files, customer data exports, and config files | Free |
| **Phase 2: Pre-migration (now)** | `Presidio` | Scan your existing data stores for PII; anonymize before uploading to cloud | Free |
| **Phase 3: Pre-migration (now)** | `Privado` | Run a static code scan to map data flows; generate GDPR RoPA report | Free |
| **Phase 4: Migration** | `SOPS + age` | Encrypt secrets/configs in your repo with age keys; transition to cloud KMS later | Free → cloud KMS costs |
| **Phase 5: Post-migration** | `Vault` (optional) | Adopt if you need dynamic secrets, multi-team access control, or encryption-as-a-service | Free tier → enterprise if needed |

### 💡 Key Insight: Start Simple, Scale Later

You don't need Vault on day one. The **age + SOPS + Presidio** trio covers encryption, secrets management, and PII detection at zero cost with minimal learning curve. Add Vault only when you need enterprise-grade secrets lifecycle management.

---

## 🔍 Issue Tracker Highlights (Cloud & SMB Relevance)

| Tool | Relevant Issues | Cloud/SMB Implication |
|------|----------------|----------------------|
| Presidio | Docker/K8s deployment configs built-in; Azure OpenAI PR #1801 | Cloud-ready out of the box |
| Vault | #25515 (smaller Docker image), #31727 (AWS sovereign cloud), #31712 (GCS memory) | Cloud-native but resource-heavy for SMB |
| age | #136 (re-encryption for new recipients), #366 (key passphrase protection) | Local tool, cloud-agnostic |
| SOPS | #2032 (Tencent KMS), #2148 (Alibaba KMS), #2170 (KMIP generic KMS), #2179 (context timeouts) | Expanding cloud provider support actively |
| Privado | #50 (scan results in repo), #579 (Docker image pull failure), #277 (cloud UI) | Local-first; cloud sync optional |

---

## 📚 Further Reading

- [Presidio documentation](https://microsoft.github.io/presidio)
- [Vault documentation](https://developer.hashicorp.com/vault/docs)
- [age specification](https://age-encryption.org/v1)
- [SOPS documentation](https://getsops.io/docs/)
- [Privado documentation](https://docs.privado.ai)

---

## 🤝 Contributing

This is a personal research repo, but if you're another SMB owner evaluating cloud security tools, feel free to open an issue with your findings or questions!

## License

Research documentation — no code license needed. Individual tools have their own licenses (see above).
