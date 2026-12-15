DNSSEC

DNSSEC provides cryptographic authentication of DNS data.

Unbound can validate DNSSEC responses when configured with a valid root trust anchor.

Trust anchor

The stable configuration intentionally leaves the trust-anchor path to the operating system installation.

On Debian-family systems, the dns-root-data package commonly provides the root trust-anchor material.

Check your installation:

bash
dpkg -L dns-root-data


Check the installed Unbound configuration:

bash
sudo unbound-checkconf


Consult your distribution's documentation for initialization, permissions and automatic trust-anchor updates.

Do not assume a root.key file exists at the same path on every Linux distribution.

Validation test

A useful DNSSEC test domain is:

bash
dig @127.0.0.1 -p 5335 cloudflare.com A +dnssec


A valid signed response commonly includes the AD flag when validation is successful.

Test a deliberately broken DNSSEC domain using a reputable DNSSEC test service. A validating resolver should return a validation failure rather than treating bogus data as valid.

Maintenance

Keep the root trust anchor updated. Do not disable DNSSEC validation simply to hide configuration or connectivity problems.
