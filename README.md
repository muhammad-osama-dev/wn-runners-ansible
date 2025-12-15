# Windows GitLab Runners - Ansible Playbook

This Ansible playbook automates the installation and configuration of GitLab runners on Windows hosts for your self-hosted GitLab instance.

## Prerequisites

1. **Ansible Control Node** (Linux/MacOS with Ansible installed)
   ```bash
   pip install ansible pywinrm
   ```

2. **Windows Hosts** with:
   - PowerShell 3.0 or higher
   - WinRM enabled and configured
   - Administrator access
   - Network connectivity to your GitLab instance

3. **GitLab Registration Token**
   - Project-level: Go to your project → Settings → CI/CD → Runners → Expand "Expand"
   - Group-level: Go to your group → Settings → CI/CD → Runners
   - Instance-level: Go to Admin Area → Overview → Runners

## WinRM Configuration on Windows Hosts

Before running the playbook, configure WinRM on your Windows hosts:

### Option 1: Quick Configuration (HTTP, Basic Auth)
Run as Administrator on Windows:
```powershell
winrm quickconfig
winrm set winrm/config/service/auth '@{Basic="true"}'
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
```

### Option 2: Secure Configuration (HTTPS, Certificate-based)
```powershell
# Create self-signed certificate
$cert = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME -CertStoreLocation Cert:\LocalMachine\My
winrm create winrm/config/Listener?Address=*+Transport=HTTPS "@{Hostname=`"$env:COMPUTERNAME`";CertificateThumbprint=`"$($cert.Thumbprint)`"}"

# Configure authentication
winrm set winrm/config/service/auth '@{Basic="true"}'
```

## Installation

1. **Install Ansible Collections:**
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. **Update Inventory:**
   Edit `inventory.yml` with your Windows host details:
   - Update IP addresses
   - Update usernames
   - Set passwords or use `--ask-pass` / `ansible-vault`

3. **Configure Variables:**

   **Option A: Using GitLab CI/CD Variables (Recommended if repo is on GitLab)**
   - CI/CD variables are used **only for sensitive credentials and certificates**
   - See `GITLAB_CI_VARIABLES.md` for required CI/CD variables
   - Set sensitive variables: Settings → CI/CD → Variables → Expand
     - `WINDOWS_RUNNER_HOST`, `WINDOWS_RUNNER_PASSWORD` (masked, protected)
     - `GITLAB_RUNNER_REGISTRATION_TOKEN` (masked, protected)
     - `GITLAB_CA_CERTIFICATE_CONTENT` (if needed, file type, masked, protected)
   - Non-sensitive config goes in `group_vars/windows_runners.yml` (see Option B)
   - The `.gitlab-ci.yml` pipeline will merge CI/CD variables with your config file

   **Option B: Using group_vars (required for non-sensitive config)**
   - Copy `group_vars/windows_runners.yml.example` to `group_vars/windows_runners.yml`
   - Edit with your GitLab configuration:
     - `gitlab_url`: Your GitLab instance URL
     - `gitlab_registration_token`: Your registration token
   - Optional: Configure certificates for self-hosted GitLab (see Certificate Configuration section)

   **Option C: Using inventory.yml**
   - Edit variables in `inventory.yml` vars section

## Usage

### Using GitLab CI/CD Pipeline

If your repository is hosted on GitLab, you can use the included `.gitlab-ci.yml`:

1. Configure CI/CD variables in GitLab (Settings → CI/CD → Variables)
   - See `GITLAB_CI_VARIABLES.md` for the complete list
   - Minimum required: `WINDOWS_RUNNER_HOST`, `WINDOWS_RUNNER_PASSWORD`, `GITLAB_RUNNER_REGISTRATION_TOKEN`

2. Push your code and run the pipeline:
   - Go to CI/CD → Pipelines
   - Click "Play" on the `configure-windows-runners` job (manual trigger)

The pipeline will automatically generate `inventory.yml` and `group_vars/windows_runners.yml` from your CI/CD variables.

### Local Usage (Basic)
```bash
# Using password prompt
ansible-playbook -i inventory.yml playbook.yml --ask-pass

# Using inventory password (less secure)
ansible-playbook -i inventory.yml playbook.yml

# Using ansible-vault encrypted password
ansible-playbook -i inventory.yml playbook.yml --ask-vault-pass
```

### Advanced Usage

**Override variables from command line:**
```bash
ansible-playbook -i inventory.yml playbook.yml \
  -e "gitlab_url=https://gitlab.example.com" \
  -e "gitlab_registration_token=your_token_here" \
  --ask-pass
```

**Target specific hosts:**
```bash
ansible-playbook -i inventory.yml playbook.yml --limit windows-runner-01 --ask-pass
```

**Check mode (dry-run):**
```bash
ansible-playbook -i inventory.yml playbook.yml --check --ask-pass
```

## Configuration Options

### Certificate Configuration for Self-Hosted GitLab

If your GitLab instance uses a self-signed certificate, you need to configure certificate trust:

**Option 1: Provide certificate file path** (certificate must exist on Windows host)
```yaml
gitlab_ca_certificate_path: "C:\\certs\\gitlab-ca.crt"
```

**Option 2: Provide certificate content** (certificate will be written to runner directory)
```yaml
gitlab_ca_certificate_content: |
  -----BEGIN CERTIFICATE-----
  MIIF... (your CA certificate content here)
  -----END CERTIFICATE-----
```

**Option 3: Skip TLS verification** (NOT RECOMMENDED for production)
```yaml
gitlab_skip_tls_verification: true
```

To get your GitLab CA certificate:
```bash
# On Linux/Mac
openssl s_client -showcerts -connect gitlab.example.com:443 </dev/null 2>/dev/null | openssl x509 -outform PEM > gitlab-ca.crt
```

### Runner Executors

The playbook supports different executor types for Windows:

#### Shell Executor (Default)
Uses PowerShell or CMD to execute jobs directly on Windows:
```yaml
gitlab_runner_executor: "shell"
gitlab_runner_shell: "powershell"  # or "cmd"
```

#### Docker-Windows Executor
Requires Docker Desktop for Windows with Windows containers enabled:
```yaml
gitlab_runner_executor: "docker-windows"
gitlab_runner_docker_image: "mcr.microsoft.com/windows/servercore:ltsc2022"
gitlab_runner_docker_privileged: false
gitlab_runner_docker_volumes: []
```

#### Docker Executor
For running Linux containers on Windows (requires WSL2 or Docker Desktop):
```yaml
gitlab_runner_executor: "docker"
gitlab_runner_docker_host: "npipe:////./pipe/docker_engine"
gitlab_runner_docker_image: "alpine:latest"
```

### Config.toml Location

The GitLab Runner configuration file is located at:
- **Windows Path**: `C:\GitLab-Runner\config.toml`

The playbook manages this file automatically:
- On first run: Registers runner and creates config.toml
- On subsequent runs: Updates configuration while preserving the runner token
- Configuration is templated from `roles/gitlab-runner-windows/templates/config.toml.j2`

To manually view or edit:
```powershell
notepad C:\GitLab-Runner\config.toml
```

### Runner Tags

Configure tags in `playbook.yml`:
```yaml
gitlab_runner_tags: ["windows", "docker", "production"]
```

Jobs in `.gitlab-ci.yml` can then target these runners:
```yaml
windows_job:
  tags:
    - windows
  script:
    - echo "Running on Windows runner"
```

## Troubleshooting

### Connection Issues

1. **Test WinRM connectivity:**
   ```bash
   ansible windows_runners -i inventory.yml -m win_ping --ask-pass
   ```

2. **Check WinRM status on Windows:**
   ```powershell
   winrm enumerate winrm/config/Listener
   Get-Service WinRM
   ```

### Runner Not Registering

1. **Check GitLab URL and token:**
   - Ensure the token is valid and not expired
   - Verify network connectivity to GitLab

2. **Certificate issues with self-hosted GitLab:**
   - Verify certificate path or content is correct
   - Check certificate file permissions
   - Try with `gitlab_skip_tls_verification: true` temporarily to test

3. **Manual registration test:**
   ```powershell
   cd C:\GitLab-Runner
   .\gitlab-runner.exe register
   ```

4. **Check config.toml:**
   ```powershell
   Get-Content C:\GitLab-Runner\config.toml
   ```

### Service Issues

1. **Check service status:**
   ```powershell
   Get-Service "GitLab Runner"
   ```

2. **View logs:**
   ```powershell
   Get-Content "C:\GitLab-Runner\*.log"
   ```

## Security Best Practices

1. **Use HTTPS for WinRM:**
   Configure certificate-based authentication instead of basic auth

2. **Use Ansible Vault:**
   Encrypt sensitive passwords in inventory:
   ```bash
   ansible-vault encrypt_string 'your_password' --name 'ansible_password'
   ```

3. **Limit runner access:**
   - Use project/group-level tokens instead of instance tokens
   - Configure `run_untagged="false"` for better security

4. **Network security:**
   - Use firewall rules to restrict WinRM access
   - Consider using VPN or bastion hosts

## Updating Runners

To update GitLab Runner to a newer version:
```bash
ansible-playbook -i inventory.yml playbook.yml \
  -e "gitlab_runner_version=v16.8.0" \
  --ask-pass
```

## Project Structure

```
.
├── .gitlab-ci.yml                                 # GitLab CI/CD pipeline definition
├── playbook.yml                                    # Main Ansible playbook
├── inventory.yml                                   # Inventory file with Windows hosts (template)
├── requirements.yml                                # Ansible collection dependencies
├── ansible.cfg                                     # Ansible configuration
├── GITLAB_CI_VARIABLES.md                         # GitLab CI/CD variables documentation
├── group_vars/
│   ├── windows_runners.yml.example                # Example group variables
│   └── windows_runners.yml                        # Generated from CI/CD or created manually
└── roles/
    └── gitlab-runner-windows/                     # Main role
        ├── defaults/
        │   └── main.yml                           # Default variables
        ├── handlers/
        │   └── main.yml                           # Service restart handlers
        ├── tasks/
        │   ├── main.yml                           # Main installation tasks
        │   └── certificate.yml                    # Certificate handling tasks
        └── templates/
            └── config.toml.j2                     # GitLab Runner config template
```

## Additional Resources

- [GitLab Runner Documentation](https://docs.gitlab.com/runner/)
- [Windows Executor](https://docs.gitlab.com/runner/executors/shell.html)
- [Ansible Windows Guide](https://docs.ansible.com/ansible/latest/os_guide/windows.html)

