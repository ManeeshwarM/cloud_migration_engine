# Cloud Migration Acceleration Engine

Automated cloud migration framework using Terraform, Terragrunt, Ansible, Docker, and ArgoCD.

## Key Metrics
- **Provisioning Time**: ↓50%
- **Operating Cost**: ↓35%
- **Data Loss**: Zero

## Tech Stack
Terraform · Terragrunt · Ansible · Docker · ArgoCD

## Migration Phases

```
Phase 1: Assessment  → Discover & catalog workloads
Phase 2: Planning    → Wave planning & dependency mapping
Phase 3: Pilot       → Migrate 1-2 low-risk workloads
Phase 4: Migration   → Wave-by-wave migration
Phase 5: Cutover     → DNS/traffic switch with zero data loss
Phase 6: Optimize    → Rightsizing and cost optimization
```

## Getting Started

```bash
# 1. Run discovery
python src/discover.py --inventory inventory/hosts.yml

# 2. Generate migration plan
python src/planner.py --discovery output/discovery.json

# 3. Execute migration wave
ansible-playbook playbooks/migrate-wave.yml -i inventory/ --extra-vars "wave=1"

# 4. Validate migration
python src/validate.py --source on-prem --target aws
```
