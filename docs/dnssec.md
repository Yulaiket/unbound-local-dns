
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>DNSSEC | Pi-Unbound DNS</title>
<link rel="stylesheet" href="../style.css">
</head>
<body>
<header>
<div class="brand">PI-UNBOUND <span>/ DNS</span></div>
<nav>
<a href="../index.html">Home</a>
<a href="../index.html#config">Configuration</a>
<a href="installation.html">Installation</a>
<a href="../index.html#docs">Documentation</a>
</nav>
</header>

<div class="hero">
<span class="tag">DNS SECURITY</span>
<h1>DNSSEC validation</h1>
<p>Authenticating DNS responses with cryptographic signatures.</p>
</div>

<main>
<section>
<h2>What is DNSSEC?</h2>
<p class="lead">DNS Security Extensions help verify that DNS data has not been forged or altered during resolution.</p>
<div class="card">
<p>Unbound performs DNSSEC validation using a trusted root anchor and the DNSSEC chain of trust.</p>
</div>
</section>

<section>
<h2>Trust anchor configuration</h2>
<p>Your official configuration uses:</p>
<pre><code>auto-trust-anchor-file: "/var/lib/unbound/root.key"</code></pre>
<div class="notice warning">
This path is specific to your intended installation. Verify that the file exists, is accessible to Unbound and is maintained by the appropriate trust-anchor update mechanism.
</div>
</section>

<section>
<h2>Check the installed package</h2>
<pre><code>dpkg -L dns-root-data</code></pre>
<p>Consult your distribution's Unbound documentation for the correct initialization and permissions.</p>
</section>

<section>
<h2>Test DNSSEC responses</h2>
<pre><code>dig @127.0.0.1 -p 5335 cloudflare.com A +dnssec</code></pre>
<p>Inspect the response flags and DNSSEC records.</p>
</section>

<section>
<h2>Test validation failures</h2>
<p>Use a deliberately broken DNSSEC test domain, such as:</p>
<pre><code>dig @127.0.0.1 -p 5335 dnssec-failed.org A</code></pre>
<p>A correctly validating resolver should reject bogus DNSSEC data, typically with a SERVFAIL response.</p>
<div class="notice">
A successful response from a normal signed domain alone does not prove DNSSEC validation is working. Test both valid and deliberately bogus domains.
</div>
</section>

<section>
<h2>Maintenance</h2>
<div class="card">
<ul>
<li>Keep the system clock accurate.</li>
<li>Maintain the root trust anchor.</li>
<li>Keep Unbound updated.</li>
<li>Investigate validation failures instead of disabling DNSSEC.</li>
</ul>
</div>
</section>
</main>

<footer>PI-UNBOUND DNS · DNSSEC documentation</footer>
</body>
</html>

