# Real-Time DevOps Use Cases with Claude Code

## 1. Terraform Code Review

**Scenario:** Review Terraform infrastructure code.

Claude Code can:
- Analyse Terraform files.
- Identify configuration and security issues.
- Suggest improvements.
- Run `terraform fmt` and `terraform validate`.

**Important:** Do not run `terraform apply` without proper approval.

## 2. Kubernetes Troubleshooting

**Scenario:** A Kubernetes pod is failing.

Claude Code can:
- Inspect Kubernetes YAML files.
- Analyse pod events and logs.
- Suggest fixes for CrashLoopBackOff.
- Help validate deployment configurations.

Example command:

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

## 3. CI/CD Pipeline Debugging

**Scenario:** GitHub Actions pipeline is failing.

Claude Code can:
- Analyse workflow YAML files.
- Identify incorrect steps.
- Check environment variables.
- Suggest fixes.
- Help validate the pipeline.

## 4. Python Automation

**Scenario:** Automate repetitive DevOps tasks.

Claude Code can:
- Generate Python scripts.
- Read YAML and JSON files.
- Automate cloud operations.
- Create unit tests.
- Debug Python errors.

## 5. Security Review

**Scenario:** Identify security issues in a repository.

Claude Code can:
- Find hardcoded credentials.
- Review IAM permissions.
- Identify insecure configurations.
- Suggest security improvements.

Never expose secrets in prompts or logs.

## 6. SRE and Incident Troubleshooting

**Scenario:** Production application is experiencing high latency.

Claude Code can:
- Analyse application logs.
- Review configuration changes.
- Help investigate possible root causes.
- Suggest troubleshooting steps.
- Prepare an incident summary.

Production changes should follow the team's approval process.

## Quick Exam Revision

| Use Case | Claude Code Capability |
|---|---|
| Terraform | Review infrastructure code |
| Kubernetes | Analyse deployment and pod issues |
| CI/CD | Debug pipeline failures |
| Python | Generate automation scripts |
| Security | Identify configuration risks |
| SRE | Assist incident investigation |