Pi-hole Integration

Pi-Unbound DNS can provide recursive resolution behind Pi-hole.

Architecture
text
Client → Pi-hole → Unbound → DNS hierarchy

Configuration

Open Pi-hole's DNS settings.

Add a custom IPv4 upstream:

text
127.0.0.1#5335


Disable other upstream resolvers if Unbound is intended to handle all ordinary external queries.

Testing
bash
dig @127.0.0.1 -p 5335 example.com A


Test through Pi-hole as well:

bash
dig @127.0.0.1 example.com A


Check the Pi-hole query log to verify that client requests are being processed correctly.

Do not configure Unbound to forward queries back to Pi-hole.
