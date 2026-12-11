1. Project Overview
The purpose of this project is to demonstrate how Ansible can automate routine IT operations on Windows and Linux systems. The project includes software installation, security configuration, system monitoring, operating system updates, and server deployment.

The automation is organized into nine reusable roles and two main playbooks. This structure reduces the need to maintain separate playbooks for each task and makes it easier to reuse and maintain the automation. These practices could help small IT departments, including tribal organizations, reduce repetitive work and maintain consistent system configurations.
2. Project Structure
final/
├── inventory
├── windows.yml
├── linux.yml
├── roles/
│   ├── windows_bitlocker/
│   ├── windows_monitoring/
│   ├── windows_security/
│   ├── windows_software/
│   ├── windows_updates/
│   ├── email_server/
│   ├── freeradius/
│   ├── linux_firewall/
│   └── nginx/
├── LICENSE
└── README.md
Each role contains tasks/main.yml. The email_server and freeradius roles also contain handlers/main.yml and vars/main.yml. The nginx role contains vars/main.yml. Configuration content is defined directly in the tasks rather than in separate template files.
3. System Requirements
Ansible control system
- Ansible with Python and the collections listed below.
- Python WinRM support (pywinrm) for Windows connections.
- Network connectivity to the Windows and Linux managed systems.
- Git to obtain and maintain the repository.
Windows managed system
- Windows with PowerShell, Microsoft Defender and BitLocker support.
- A ready TPM for the BitLocker role and a C: drive.
- Administrative access, including the ability to run the Microsoft 365 installation as SYSTEM.
- WinRM configured for HTTPS on TCP port 5986 with Basic authentication, matching the current inventory.
- Internet access to download application installers and obtain Windows updates.
Linux managed system
- AlmaLinux or a compatible DNF-based Linux system. The code is written for AlmaLinux-style package names and service paths; other distributions have not been verified.
- Python, SSH access and sudo privileges.
- A functioning firewalld service; the roles configure firewall rules but do not install or start firewalld.
- Internet access to install packages.
- An IPv4 address available through Ansible facts for NGINX certificate generation.
No exact operating system, Python or Ansible version is pinned in the project.
4. Ansible Collections and Dependencies
The following collections are referenced by the role code:
Collection	Purpose
ansible.windows	Windows packages, files, PowerShell and updates
community.windows	Windows Firewall rule
ansible.posix	firewalld configuration
community.general	Local Postfix email test
community.crypto	NGINX private key, CSR and self-signed certificate


Install the collections on the control system:
ansible-galaxy collection install ansible.windows community.windows ansible.posix community.general community.crypto
python3 -m pip install pywinrm passlib
Install Python dependencies in the environment used by Ansible. passlib supports the password hashing used by the email role. The NGINX role installs python3-cryptography on the managed Linux system. Other Linux application packages are installed by their respective roles.

The current project does not include a requirements.yml or pin collection versions.
5. Inventory Configuration
The project uses an INI-format file named inventory in the project root. It contains two groups: windows_hosts and linux_hosts.

The following example preserves the current connection structure while replacing environment-specific addresses and credentials with placeholders. It also omits the current plaintext password; provide it securely when connecting.
[windows_hosts]
WINDOWS_IP

[linux_hosts]
LINUX_IP ansible_user=LINUX_USERNAME

[windows_hosts:vars]
ansible_port=5986
ansible_connection=winrm
ansible_winrm_transport=basic
ansible_user=WINDOWS_USERNAME
ansible_winrm_server_cert_validation=ignore
Replace the placeholders with the appropriate values. The existing inventory disables WinRM certificate validation, which is a lab configuration and should not be used in production. Use a trusted certificate and enable validation in a production environment.

From the project root, check the inventory and test connectivity:
ansible-inventory -i inventory --graph
ansible windows_hosts -i inventory -m ansible.windows.win_ping --ask-pass
ansible linux_hosts -i inventory -m ansible.builtin.ping
6. Required Variables
The following variables are defined in the project. Update the role variable files to match the target environment. Sensitive values are intentionally not reproduced here.
File	Variable	Purpose / current setting
inventory	ansible_user	Windows and Linux connection accounts
inventory	ansible_password	Windows connection password; currently plaintext and must be removed
roles/email_server/vars/main.yml	postfix_user	Local mail account
Same	postfix_user_password	SHA-512 password hash generated from a currently hardcoded password
Same	postfix_myhostname	Postfix hostname
Same	postfix_inet_interfaces	loopback-only
roles/freeradius/vars/main.yml	radius_client_name	RADIUS client name
Same	radius_client_ip	Client network in CIDR notation
Same	radius_shared_secret	Configured client shared secret
Same	test_username	Local RADIUS test account
Same	test_password	Local RADIUS test password
roles/nginx/vars/main.yml	domain_name	Server name; currently the Linux host IP address
Same	ssl_dir	/etc/ssl/nginx
Same	cert_days	3650


The Windows roles and Linux firewall role do not contain separate variable files. Their settings are defined directly in their tasks. Examples include the Windows C: drive, RDP TCP port 3389, application download URLs, and the HTTP and HTTPS firewall services.

The FreeRADIUS authentication command also contains a hardcoded localhost shared secret separate from radius_shared_secret. The local test depends on the localhost client configuration matching that secret.
7. Running the Playbooks
Clone the repository and change into its root directory. Install the dependencies and configure the inventory and role variables before running the playbooks.
git clone <repository-url>
cd final
The project contains two main playbooks rather than nine separate playbook files. Both use roles from the root roles/ directory. The Linux playbook enables privilege escalation with become: true.

Important: Before executing or publishing the project, address the sensitive information issues in Section 8, especially the BitLocker recovery-key output. The following commands describe how the current playbooks are invoked, not a confirmation that they have been safely tested.
Windows automation
ansible-playbook -i inventory windows.yml --ask-pass
The roles execute in the following order:
Role	Function
windows_bitlocker	Checks C: protection status, checks TPM readiness, adds a recovery password protector and enables XTS-AES-256 used-space-only encryption when protection is not on.
windows_monitoring	Displays processor facts, calculates used memory in MB, and reports total, used and remaining C: drive space in GB.
windows_security	Enables an inbound RDP TCP 3389 firewall rule, checks Defender real-time protection and enables it if disabled.
windows_software	Installs Firefox, Chrome and VLC using MSI packages. Downloads and extracts the Office Deployment Tool in C:\temp and silently installs 64-bit Microsoft 365 Apps using the Current Channel.
windows_updates	Requests updates across all categories and enables automatic reboot handling.


Run during an appropriate maintenance window because encryption, software installation and updates may affect system availability.
Linux automation
ansible-playbook -i inventory linux.yml
If the Linux account requires a sudo password, add --ask-become-pass.
Role (execution order)	Function
email_server	Installs Postfix, cyrus-sasl-plain and s-nail; creates a local user; configures loopback-only mail; starts and enables Postfix; sends a local test email and displays the mailbox content.
freeradius	Installs FreeRADIUS, freeradius-utils, OpenSSL and make; generates default certificates; configures a client and test user; validates configuration with radiusd -XC; enables the radius firewall service; starts radiusd and runs a localhost authentication test.
linux_firewall	Enables HTTP and HTTPS firewalld services immediately and permanently.
nginx	Installs NGINX and cryptography dependencies, generates a 2048-bit private key and self-signed certificate, configures HTTP-to-HTTPS redirection and TLS 1.2/1.3, restarts and enables NGINX, and replaces the default webpage.


Postfix and FreeRADIUS use handlers to restart their services when configuration changes. Both flush handlers before testing.
Running an individual role
The current roles do not have execution tags. To run only one role, temporarily retain that role in the roles: list of the appropriate main playbook and execute that playbook. For example, retain nginx in linux.yml to configure NGINX alone. Restore the original list afterward. Ensure prerequisite roles or services are already configured.
8. Sensitive Information Protection
The current implementation is a lab project and does not yet provide adequate secrets management for a public repository.
- The inventory contains a plaintext Windows password.
- The Postfix role hashes a password, but its original plaintext value is embedded in the role variable file.
- The FreeRADIUS role contains plaintext test credentials and shared secrets, including a hardcoded localhost test secret.
- The BitLocker role retrieves and displays recovery passwords in Ansible output. This output must be removed before running the role for submission or sharing logs.
- The NGINX role generates its private key on the managed Linux host with file mode 0600. The key is not included in the supplied project files.
Before publishing, move passwords and shared secrets into encrypted Ansible Vault variables or another protected secrets-management mechanism, remove hardcoded values, and add a .gitignore for local secret files. Apply no_log: true to tasks handling secrets and remove debug output that exposes them. BitLocker recovery information must be backed up to an approved secure location and verified without displaying it in console output or screenshots.

These protections are recommended changes, not features already implemented. Rotate credentials that have been committed and review Git history for sensitive information; deleting a value from the current file does not remove it from earlier commits.
9. Validation and Troubleshooting
Check playbook syntax before execution:
ansible-playbook -i inventory windows.yml --syntax-check
ansible-playbook -i inventory linux.yml --syntax-check
Review the play recap for failed or unreachable hosts. The following checks can be used to verify the intended results; they are not claims of completed runtime testing.
Component	Verification / troubleshooting
Windows connection	Check WinRM service, HTTPS listener, TCP 5986, authentication settings and credentials.
Linux connection	Check SSH, host address, account and sudo permissions.
Software	Verify all four applications are installed; check download URLs, installer logs and pending reboots if installation fails.
Defender and firewall	Check (Get-MpComputerStatus).RealTimeProtectionEnabled and Get-NetFirewallRule -DisplayName 'Remote Desktop TCP' in PowerShell. The role does not perform a final verification after changes.
BitLocker	Check TPM readiness and protection status with Get-Tpm and Get-BitLockerVolume -MountPoint C:. Do not display or share recovery passwords.
Monitoring	Review processor facts, used memory and C: drive statistics in the output.
Updates	Review the update task output and confirm the host reconnects after reboot.
NGINX	Use sudo nginx -t and systemctl status nginx; browse to http://<linux-ip> and https://<linux-ip>. HTTP should redirect to HTTPS. A self-signed certificate may cause a browser warning.
Linux firewall	Use sudo firewall-cmd --list-services and sudo firewall-cmd --permanent --list-services to verify HTTP and HTTPS in the applicable zone.
Postfix	Check systemctl status postfix and local mailbox delivery; the role reads /var/spool/mail/<postfix_user>.
FreeRADIUS	Check systemctl status radiusd, sudo radiusd -XC and whether the authentication test returns Access-Accept. Check localhost client settings and credentials if authentication fails.
Missing modules	Install the collections listed in Section 4 and check ansible-galaxy collection list.


The current custom NGINX webpage displays the server hostname and IPv4 address and identifies AlmaLinux. It does not explicitly identify the CS320 final project.
10. Known Limitations
- The project is designed for a lab environment. Compatibility with other operating systems and collection versions has not been verified.
- WinRM certificate validation is disabled in the current inventory.
- Windows software installation does not explicitly handle installer-required reboots. The separate Windows update role requests reboot handling, but runs later.
- Microsoft 365 installation does not configure licensing or activation.
- Windows security checks Defender before changing it but does not verify the final Defender or firewall state. The RDP rule does not restrict source addresses.
- BitLocker recovery-key escrow is not implemented, and the current debug task exposes recovery information.
- Windows monitoring is a point-in-time report, not continuous monitoring. It displays used memory without a percentage and reports only the C: drive.
- The Linux firewall role adds HTTP and HTTPS services but does not explicitly verify rules or remove existing unnecessary services.
- NGINX uses a self-signed certificate and restarts on every run. Its package installation uses state: latest.
- Postfix is intended for local delivery only. Each execution sends a new test message and displays mailbox content.
- FreeRADIUS tests localhost authentication rather than authentication from the configured network client. The test output is displayed but the role does not explicitly assert that it contains Access-Accept.
- The project does not yet include a .gitignore or requirements.yml, and secrets management requires improvement before public release.
11. Source Control and License
The project uses Git for source control and is distributed under the MIT License included in LICENSE. The supplied repository history contains an initial commit and a final project commit. Additional meaningful development commits and confirmation of publication to GitHub or GitLab are needed to demonstrate the assignment's source control requirements.
Author
Liren Chen

CS320 Final Project