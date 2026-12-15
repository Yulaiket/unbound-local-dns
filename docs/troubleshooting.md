Troubleshooting
Unbound does not start

Check:

bash
sudo unbound-checkconf
sudo systemctl status unbound
sudo journalctl -u unbound -n 100 --no-pager


Check for:

Invalid directives.
Incorrect configuration paths.
File permission errors.
DNSSEC trust-anchor errors.
Port conflicts.
Port 5335 is unavailable

Check:

bash
sudo ss -lntup | grep 5335


Ensure another application is not using the same port.

DNS queries time out

Check:

IPv4 internet connectivity.
Firewall rules.
Outbound UDP and TCP port 53.
System time.
DNSSEC trust-anchor status.

Recursive DNS requires access to the DNS hierarchy, so blocking outbound DNS can prevent resolution.

DNSSEC failures

Check system time and trust-anchor initialization.

Inspect logs:

bash
sudo journalctl -u unbound --since today

DNS loop

Verify that:

AdGuard Home or Pi-hole points to Unbound.
Unbound is not configured to forward queries back to the filtering service.
The filtering service and Unbound use different ports.
Performance issues

Check CPU, memory, network connectivity and cache behavior before increasing thread counts or cache allocation.

Compare repeated queries and cold-cache queries separately.

Reporting a problem

Please include:

Hardware.
Operating system and release.
Unbound version.
Filtering DNS software.
Configuration profile.
Relevant logs with private information removed.
