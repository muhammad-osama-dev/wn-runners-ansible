# GitLab Runner Windows Role

Ansible role to install and configure GitLab Runner on Windows hosts.

## Role Variables

See `defaults/main.yml` for all available variables.

### Key Variables

- `gitlab_url`: GitLab instance URL (required)
- `gitlab_registration_token`: Registration token (required)
- `gitlab_runner_executor`: Executor type (shell, docker-windows, docker, etc.)
- `gitlab_ca_certificate_path` or `gitlab_ca_certificate_content`: For self-hosted GitLab with custom certificates

## Usage

```yaml
- hosts: windows_runners
  roles:
    - gitlab-runner-windows
  vars:
    gitlab_url: "https://gitlab.example.com"
    gitlab_registration_token: "your_token"
    gitlab_runner_executor: "shell"
```

## Dependencies

- ansible.windows collection

## License

MIT

