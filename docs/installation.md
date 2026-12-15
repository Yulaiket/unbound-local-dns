Installation Guide
Requirements
Linux system.
Unbound package.
AdGuard Home or Pi-hole (optional).
Local administrator privileges.
Working IPv4 connectivity.
Debian / Raspberry Pi OS / Ubuntu

Install Unbound:

bash
sudo apt update
sudo apt install unbound dns-root-data dnsutils


Create a configuration file:

bash
sudo nano /etc/unbound/unbound.conf.d/pi-unbound.conf


Copy the stable configuration into this file.

Validate:

bash
sudo unbound-checkconf


If validation succeeds:

bash
sudo systemctl enable unbound
sudo systemctl restart unbound
sudo systemctl status unbound


Check the listener:

bash
sudo ss -lntup | grep 5335


Test DNS:

bash
dig @127.0.0.1 -p 5335 example.com A


Test TCP:

bash
dig +tcp @127.0.0.1 -p 5335 example.com A

Other distributions

Package names, configuration directories, service names and trust-anchor locations vary.

Consult your distribution's Unbound documentation before copying configuration files.

Do not assume /etc/unbound/unbound.conf.d/ exists on every platform.

Updating

Keep the operating system and Unbound package updated.

After modifying configuration:

bash
sudo unbound-checkconf
sudo systemctl restart unbound


Review service logs if startup fails:

bash
sudo journalctl -u unbound -n 100 --no-pager
