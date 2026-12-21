# Git Branching Strategy & CI/CD Workflow

A structured Git branching model and automated deployment pipeline supporting **Development (`develop`)**, **User Acceptance Testing (`uat`)**, and **Production (`prod`)** environments. This workflow enforces code quality via pull requests, automates environment promotions, and ensures rapid, reliable rollbacks.

---

## Table of Contents
- [Branch Architecture](#branch-architecture)
- [Workflow & Promotion Pipeline](#workflow--promotion-pipeline)
- [Automated Deployments](#automated-deployments)
- [Hotfix Workflow](#hotfix-workflow)
- [Rollback Strategy](#rollback-strategy)
- [Branch Protection Rules](#branch-protection-rules)

---

## Branch Architecture

### Core Environment Branches (Long-Lived)
| Branch | Environment | Purpose | Direct Commits Allowed? |
| :--- | :--- | :--- | :--- |
| **`develop`** | Development | Active integration branch for ongoing feature work and initial QA. | ❌ No (PR only) |
| **`uat`** | Staging / UAT | Pre-production environment for stakeholder sign-off and end-to-end testing. | ❌ No (Auto-merge/PR) |
| **`master`** | Production | Live customer-facing environment. Reflects the latest stable release. | ❌ No (Auto-merge/PR) |

### Supporting Branches (Short-Lived)
* **`feature/*`** (e.g., `feature/user-auth`): Branched from `develop`. Merged back into `develop` via Pull Request (PR).
* **`bugfix/*`** (e.g., `bugfix/login-validation`): Branched from `develop` to fix issues found in Dev or UAT. Merged into `develop`.
* **`hotfix/*`** (e.g., `hotfix/payment-crash`): Branched directly from `master` for critical production issues.

---

## Workflow & Promotion Pipeline


feature/* ──(PR)──▶ develop ──(Auto-Promotion)──▶ uat ──(Approval/Auto-Promotion)──▶ master
                       │                           │                                  │
                       ▼                           ▼                                  ▼
                 [Deploy: DEV]               [Deploy: UAT]                      [Deploy: PROD]

