# ✅ Ansible Topics to Master

## Core Concepts
- What is Ansible? Architecture (Control Node, Managed Nodes)
- Agentless nature and SSH-based communication
- Inventory (static vs dynamic)
- Ad-hoc commands vs Playbooks
- YAML syntax basics for Ansible

## Inventory Management
- INI vs YAML inventory formats
- Grouping hosts and variables
- Host and group variables precedence
- Dynamic inventory (AWS EC2, Azure RM, GCP)

## Playbooks
- Structure: hosts, tasks, handlers, vars, roles
- Task execution order
- Conditional execution (`when`)
- Loops (`with_items`, `loop`)
- Tags and selective runs
- Error handling (`ignore_errors`, `failed_when`)

## Variables & Facts
- Variable precedence (14 levels)
- Registering variables
- Facts gathering and usage
- `set_fact` module

## Roles
- Role directory structure
- Role dependencies (`meta/main.yml`)
- Galaxy roles and best practices

## Modules
- Core modules: `command`, `shell`, `copy`, `template`, `file`, `service`, `yum/apt`
- Cloud modules: AWS (`ec2`, `s3`), Azure (`azure_rm_*`)
- Networking modules
- Custom modules (Python-based)

## Templates
- Jinja2 templating basics
- Filters and conditionals in templates
- Dynamic configuration files

## Vault
- Encrypting sensitive data
- Vault IDs and multiple vault passwords
- Best practices for secrets management

## Handlers & Notifications
- When to use handlers
- Triggering handlers conditionally

## Error Handling & Debugging
- `ignore_errors`, `failed_when`
- `debug` module
- Strategies for troubleshooting playbooks

## Execution Strategies
- Serial, batch, rolling updates
- `strategy: free` vs `linear`

## Performance & Scaling
- Forks and parallelism
- Callback plugins
- Ansible Pull mode

## Testing & CI/CD
- `ansible-lint`
- Molecule for role testing
- Integration with Jenkins/GitHub Actions

## Best Practices
- Idempotence
- DRY principles
- Inventory organization
- Role reuse and modularity

---

# 🔍 Common Interview Use Cases / Scenarios
- **Provisioning**: *Write a playbook to create EC2 instances and configure Nginx.*
- **Configuration Management**: *How would you enforce CIS hardening on Linux servers using Ansible?*
- **Dynamic Inventory**: *Fetch all EC2 instances tagged ‘Environment=Prod’ and apply updates.*
- **Secrets Management**: *How do you store and use database credentials securely in Ansible?*
- **Rolling Deployments**: *Deploy an app to 100 servers in batches of 10 with zero downtime.*
- **Error Handling**: *Ensure a task fails only if a specific condition is met.*
- **Templating**: *Generate Nginx config dynamically based on host variables.*
- **Multi-Cloud**: *Use Ansible to provision resources in AWS and Azure simultaneously.*
- **CI/CD Integration**: *How do you integrate Ansible playbooks into Jenkins pipelines?*
- **Custom Modules**: *When would you write a custom module? Give an example.*
- **Performance**: *How do you speed up execution for 500+ hosts?*
- **Security**: *Explain how Ansible Vault works and how you rotate vault passwords.*
