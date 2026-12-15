
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Raspberry Pi | Pi-Unbound DNS</title>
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
<span class="tag">REFERENCE HARDWARE</span>
<h1>Raspberry Pi 3B+</h1>
<p>The original reference platform for Pi-Unbound DNS.</p>
</div>

<main>
<section>
<h2>Reference specifications</h2>
<div class="card">
<table>
<tr><th>Component</th><th>Reference</th></tr>
<tr><td>Hardware</td><td>Raspberry Pi 3 Model B+</td></tr>
<tr><td>Memory</td><td>1 GB RAM</td></tr>
<tr><td>Operating system</td><td>Raspberry Pi OS</td></tr>
<tr><td>Resolver</td><td>Unbound</td></tr>
<tr><td>Filtering</td><td>AdGuard Home / Pi-hole</td></tr>
<tr><td>Transport</td><td>IPv4</td></tr>
</table>
</div>
</section>

<section>
<h2>Why Raspberry Pi 3B+?</h2>
<p class="lead">A small, low-power platform suitable for a dedicated home DNS service.</p>
<div class="grid">
<div class="card">
<h3>Low power</h3>
<p>Suitable for an always-on home network service.</p>
</div>
<div class="card">
<h3>Dedicated DNS</h3>
<p>Can run Unbound alongside a filtering DNS application.</p>
</div>
<div class="card">
<h3>Compact hardware</h3>
<p>A small footprint makes it practical for home network installations.</p>
</div>
</div>
</section>

<section>
<h2>Recommended configuration</h2>
<p>Use the official project configuration rather than substituting generic tuning examples.</p>
<a class="btn" href="../configs/unbound.conf" download>Download configuration</a>
</section>

<section>
<h2>Deployment recommendations</h2>
<div class="card">
<ul>
<li>Use a reliable power supply.</li>
<li>Prefer wired Ethernet for a fixed DNS server.</li>
<li>Monitor available memory and CPU usage.</li>
<li>Keep the operating system updated.</li>
<li>Use reliable storage.</li>
<li>Maintain DNSSEC trust-anchor updates.</li>
</ul>
</div>
</section>

<section>
<h2>Testing status</h2>
<div class="notice">
Raspberry Pi 3B+ running Raspberry Pi OS is the project's original reference environment. Record the OS release, architecture and Unbound version when reproducing the test.
</div>
<p>Other Linux platforms are compatibility targets until independently tested.</p>
</section>
</main>

<footer>PI-UNBOUND DNS · Raspberry Pi documentation</footer>
</body>
</html>

