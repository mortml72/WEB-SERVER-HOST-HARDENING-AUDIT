# WEB-SERVER-HOST-HARDENING-AUDIT

## Overview
Documented lab audit focused on checking external network exposure against local service configuration on a Linux web server, identifying exposed paths or unnecessary defaults, and verifying security settings after changes. A brief baseline check of the local gateway was also performed, with the primary focus kept on hardening the web server and host.

## Scope & Methodology
- **External vs. Internal Verification:** Compared what is visible over the network from a scanning host against what is actively listening and permitted on the target web server (`ss`, `ufw`, `sshd`, and Apache configuration checks).
- **Web & Service Review:** Checked active HTTP/HTTPS listeners, HTTP headers/methods/paths, TLS availability, directory permissions, and directory listing (`Indexes`) behavior.
- **Change Validation:** Re-ran configuration syntax checks, service reloads, and HTTP/network checks after changes to confirm intended behavior.

## Key Findings & Hardening Actions
- **Firewall & Listening Ports:** Confirmed default-deny incoming firewall policy with only required service ports permitted; verified no unintended services or unconfigured TLS listeners were exposed.
- **SSH Hardening:** Confirmed key-based authentication enabled, password authentication disabled, and root login disabled.
- **Web Directory & Exposure Controls:** Audited exposed paths (including `/dev/` and subdirectories), checked filesystem ownership/permissions, reviewed directory indexing (`Indexes`) settings, and configured an explicit Apache `ServerName` to eliminate startup warnings.

## Sanitization Note
Private IP addresses, MAC addresses, external network identifiers, and local environment details have been omitted or generalized so the repository documents methodology and outcomes without exposing private network details.


## Verification Commands
## Verification Commands

| Phase | Sanitized Command | What It Verified / Outcome |
| :--- | :--- | :--- |
| **External Exposure** | `nmap -sV -p- <TARGET_IP>` | Confirmed only intended service ports (SSH and HTTP) were externally reachable. |
| **HTTP & Web Surface** | `curl -I http://<TARGET_IP>` | Verified HTTP response headers and confirmed no unnecessary server exposure or active TLS listener on port 443. |
| **Local Port Check** | `sudo ss -tulpn` | Matched active local listening daemons against external scan results to rule out hidden listeners. |
| **Firewall Policy** | `sudo ufw status verbose` | Confirmed default-deny incoming policy with explicit allow rules limited to required ports. |
| **SSH Hardening** | `sudo sshd -T \| grep -E "permitrootlogin\|pubkeyauthentication\|passwordauthentication"` | Verified root login disabled, password authentication disabled, and key-based authentication enforced. |
| **Apache Config** | `sudo apache2ctl -t && grep -R "Indexes" /etc/apache2/` | Validated syntax with explicit `ServerName` set and audited directory listing (`Indexes`) configuration. |
SSH Hardening	sudo sshd -T | grep -E "permitrootlogin|pubkeyauthentication|passwordauthentication"	Verified root login disabled, password authentication disabled, and key-based authentication enforced.
Apache Config	sudo apache2ctl -t && grep -R "Indexes" /etc/apache2/	Validated syntax with explicit ServerName set and audited directory listing (Indexes) configuration.
