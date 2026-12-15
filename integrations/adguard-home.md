AdGuard Home Integration

Pi-Unbound DNS can provide recursive DNS resolution behind AdGuard Home.

Architecture
text
Client → AdGuard Home → Unbound → DNS hierarchy

Configuration

Open AdGuard Home:

Settings → DNS settings → Upstream DNS servers.

Add:

text
127.0.0.1:5335


Use Unbound as the intended upstream resolver and remove conflicting upstreams if you want all ordinary queries to use it.

Important

Do not configure Unbound to forward queries back to AdGuard Home. That creates a DNS loop.

Testing

From the host running both services:

bash
dig @127.0.0.1 -p 5335 example.com A


Then test through AdGuard Home using its listening address and port 53.

Verify that client filtering and local DNS records continue to work.
