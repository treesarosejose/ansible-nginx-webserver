# Ansible nginx Web Server Playbook

A beginner Ansible project built during my DevOps training. The playbook sets up a web server automatically on a managed host.

## What it does
- Installs nginx
- Deploys a custom homepage
- Starts and enables the nginx service

## Project structure

playbooks/
  webservers.yml


## How to run

ansible-playbook playbooks/webservers.yml


## Result
Tested from a control node against a managed host in a lab environment.

PLAY RECAP: ok=4, changed=3, unreachable=0, failed=0

![Playbook run](2-run-output.jpeg)

The homepage served by nginx:

![Browser result](3-browser-result.jpeg)

## Notes
- The lab host uses dnf, so the package task uses the dnf module. On Debian or Ubuntu systems, use the apt module instead.
- The web root path depends on the OS: here it is /usr/share/nginx/html.

## What I learned
- Writing a playbook in YAML with variables and tasks
- Using the dnf, copy and service modules
- Running a playbook and checking the result with curl and in the browser
- Playbooks depend on the target system
