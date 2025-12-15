# GitLab CI/CD Variables Configuration

This repository uses GitLab CI/CD variables **only for sensitive credentials and certificates**. Non-sensitive configuration should be in `group_vars/windows_runners.yml`.

Configure variables in your GitLab project: **Settings → CI/CD → Variables → Expand**

## Required CI/CD Variables (Sensitive)

### Windows Runner Connection Credentials
- `WINDOWS_RUNNER_PASSWORD` - Windows password for connecting to runner
  - ⚠️ **Mark as Masked and Protected**
  - IP addresses and usernames should be in `inventory.yml` file

### GitLab Registration Token
- `GITLAB_RUNNER_REGISTRATION_TOKEN` - Registration token from GitLab
  - ⚠️ **Mark as Masked and Protected**
  - Get it from:
    - Project-level: Settings → CI/CD → Runners → Expand → Registration token
    - Group-level: Group Settings → CI/CD → Runners → Registration token
    - Instance-level: Admin Area → Overview → Runners → Registration token

## Optional CI/CD Variables (Sensitive)

### GitLab Instance URL
- `GITLAB_URL` - GitLab instance URL (optional, defaults to `CI_SERVER_URL` automatically)
  - Only set if your GitLab instance is different from where the CI/CD is running
  - Example: `https://gitlab.example.com`

### Certificate Configuration (for self-hosted GitLab)
- `GITLAB_CA_CERTIFICATE_PATH` - Path to CA certificate on Windows host
  - Example: `C:\\certs\\gitlab-ca.crt`
  - ⚠️ **Mark as Protected** (optional)
- `GITLAB_CA_CERTIFICATE_CONTENT` - CA certificate content (alternative to path)
  - Paste the full certificate including BEGIN/END lines
  - ⚠️ **Mark as File, Masked, and Protected** for large certificates
- `GITLAB_SKIP_TLS_VERIFICATION` - Set to `true` to skip TLS verification (NOT RECOMMENDED)
  - Only use for testing


## Non-Sensitive Configuration

**Do NOT use CI/CD variables for these** - configure them in `group_vars/windows_runners.yml`:

- `gitlab_runner_description` - Runner description
- `gitlab_runner_tags` - Runner tags
- `gitlab_runner_executor` - Executor type (shell, docker-windows, docker, etc.)
- `gitlab_runner_shell` - Shell type (powershell, cmd)
- `gitlab_runner_concurrent` - Number of concurrent jobs
- `gitlab_runner_docker_image` - Docker image
- `gitlab_runner_docker_volumes` - Docker volumes
- And other non-sensitive settings (see `group_vars/windows_runners.yml.example`)

## Variable Protection

For all sensitive variables (passwords, tokens, certificates), enable:
- ✅ **Masked** - Hides the value in job logs
- ✅ **Protected** - Only available to protected branches/tags
- ✅ **File** - For large content like certificates (optional)

## Example Minimum Setup

```
Required:
  WINDOWS_RUNNER_HOST = 192.168.1.100
  WINDOWS_RUNNER_PASSWORD = your_password (Masked, Protected)
  GITLAB_RUNNER_REGISTRATION_TOKEN = your_token (Masked, Protected)

Optional (if needed):
  GITLAB_URL = https://gitlab.example.com
  GITLAB_CA_CERTIFICATE_CONTENT = -----BEGIN CERTIFICATE-----... (File, Masked, Protected)
```

## Running the Pipeline

1. Configure sensitive variables in GitLab CI/CD settings (above)
2. Edit `group_vars/windows_runners.yml.example` with your non-sensitive configuration
3. Rename it to `group_vars/windows_runners.yml` and commit (or let CI/CD generate it)
4. Push code to `main` or `master` branch
5. Go to CI/CD → Pipelines
6. Click "Play" button on the `configure-windows-runners` job (manual trigger)

The pipeline will:
- Generate `inventory.yml` with credentials from CI/CD variables
- Generate/merge `group_vars/windows_runners.yml` with sensitive values from CI/CD variables
- Run the Ansible playbook to configure Windows runners
