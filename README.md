# DevSecOps Security Automation Platform

[![Trivy](https://img.shields.io/badge/Scanner-Trivy-blue)](https://trivy.dev/)
[![Checkov](https://img.shields.io/badge/IaC-Checkov-green)](https://www.checkov.io/)
[![OPA](https://img.shields.io/badge/Policy-OPA-7A00C5)](https://www.openpolicyagent.org/)
[![OWASP](https://img.shields.io/badge/DAST-OWASP%20ZAP-orange)](https://www.zaproxy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Comprehensive DevSecOps security automation platform that integrates security scanning, compliance checking, and policy enforcement across the entire software delivery pipeline. Implements OWASP, CIS, NIST, and SOC2 controls with centralized reporting and automated remediation.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DEVSECOPS SECURITY PIPELINE                      │
│                                                                     │
│  CODE          BUILD           TEST              DEPLOY             │
│  ───────────────────────────────────────────────────────────────►   │
│                                                                     │
│  ┌──────────┐  ┌───────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   SAST   │  │  SCA/OSS  │  │     DAST     │  │   Runtime    │  │
│  │ SonarQube│  │   Snyk    │  │  OWASP ZAP   │  │   Falco      │  │
│  │ Semgrep  │  │ OWASP Dep │  │  Nuclei      │  │   Sysdig     │  │
│  └──────────┘  └───────────┘  └──────────────┘  └──────────────┘  │
│                                                                     │
│  ┌──────────┐  ┌───────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Secrets  │  │ Container │  │  IaC Scan    │  │  Compliance  │  │
│  │ Detect   │  │  Trivy    │  │  Checkov     │  │  AWS Config  │  │
│  │ Gitleaks │  │  Grype    │  │  tfsec       │  │  Azure Policy│  │
│  └──────────┘  └───────────┘  └──────────────┘  └──────────────┘  │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │           CENTRALIZED SECURITY REPORTING                     │  │
│  │   Defect Dojo │ Security Hub │ SARIF → GitHub │ Grafana      │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Features

- **SAST Pipeline** – SonarQube and Semgrep for static application security testing with quality gates
- **SCA / OSS Scanning** – Snyk and OWASP Dependency-Check for open source vulnerability detection
- **Container Image Scanning** – Trivy and Grype for CVE scanning with severity thresholds and admission blocking
- **Secret Detection** – Gitleaks in pre-commit hooks and GitHub Actions for leaked credentials
- **DAST Integration** – OWASP ZAP baseline and full scans against staging environments
- **IaC Security** – Checkov, tfsec, and Terrascan for Terraform/Bicep/CloudFormation misconfiguration
- **OPA Policies** – Rego-based admission control policies for Kubernetes (image registry, pod security)
- **Supply Chain Security** – Cosign image signing + SBOM (Syft) + SLSA provenance (Tekton Chains)
- **Compliance Dashboards** – CIS Benchmark, NIST 800-53, SOC2 automated evidence collection
- **Defect Dojo Integration** – Centralized vulnerability management with deduplication and SLA tracking

---

## Repository Structure

```
devsecops-security-automation/
├── README.md
├── .gitignore
├── .pre-commit-config.yaml         # Gitleaks + hooks
│
├── scanning/
│   ├── sast/
│   │   ├── sonarqube/
│   │   │   ├── sonar-project.properties
│   │   │   └── docker-compose.yml  # Local SonarQube
│   │   └── semgrep/
│   │       └── rules/              # Custom Semgrep rules
│   ├── container/
│   │   ├── trivy-config.yaml       # Trivy scan configuration
│   │   └── grype-config.yaml
│   ├── iac/
│   │   ├── checkov-config.yaml
│   │   └── tfsec-config.yaml
│   └── secrets/
│       └── gitleaks.toml           # Gitleaks configuration
│
├── policies/
│   ├── opa/
│   │   ├── image-registry.rego     # Allow only approved registries
│   │   ├── pod-security.rego       # Pod security standards
│   │   └── network-policy.rego     # Require NetworkPolicies
│   └── kyverno/
│       ├── require-image-signature.yaml
│       ├── restrict-image-tag-latest.yaml
│       └── add-default-securitycontext.yaml
│
├── supply-chain/
│   ├── cosign/
│   │   ├── sign-image.sh           # Image signing workflow
│   │   └── verify-image.sh
│   └── sbom/
│       └── generate-sbom.sh        # Syft SBOM generation
│
├── compliance/
│   ├── cis-benchmark/
│   │   ├── aws-cis.yaml            # AWS CIS Config rules
│   │   └── k8s-cis.yaml            # kube-bench CIS checks
│   └── reports/
│       └── compliance-dashboard.json
│
├── .github/
│   └── workflows/
│       ├── sast-scan.yml
│       ├── container-scan.yml
│       ├── iac-scan.yml
│       ├── dast-scan.yml
│       └── secret-scan.yml
│
└── docs/
    ├── security-controls.md
    ├── vulnerability-management.md
    └── compliance-mapping.md
```

---

## Quick Start

```bash
# Run all security scans locally
docker run --rm -v $(pwd):/workspace aquasec/trivy fs /workspace

# Run Checkov on Terraform
checkov -d terraform/ --output sarif > checkov-results.sarif

# Run Semgrep SAST
semgrep --config=auto src/

# Scan for secrets
gitleaks detect --source . --verbose

# Run OWASP ZAP baseline
docker run -t owasp/zap2docker-stable zap-baseline.py \
  -t https://staging.myapp.com \
  -r zap-report.html

# Verify container image signature
cosign verify ghcr.io/bharats487/my-image:latest \
  --certificate-identity-regexp ".*" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

---

## GitHub CLI — Create & Upload

```bash
gh repo create devsecops-security-automation \
  --public \
  --description "DevSecOps security automation platform with SAST, SCA, DAST, IaC scanning, OPA policies, Cosign supply chain security, and compliance automation"

gh repo edit bharats487/devsecops-security-automation \
  --add-topic devsecops \
  --add-topic security \
  --add-topic trivy \
  --add-topic opa \
  --add-topic checkov \
  --add-topic cloud-security \
  --add-topic cicd \
  --add-topic compliance

git init && git checkout -b main
git add . && git commit -m "feat: DevSecOps security automation platform"
git remote add origin https://github.com/bharats487/devsecops-security-automation.git
git push -u origin main
```

---

## License

MIT License — see [LICENSE](LICENSE)
