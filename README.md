<!-- NAV -->
<div align="center">
  <strong style="font-family:monospace; color:#00e5ff;">// ABDELHAMID BELDJOUHRI</strong>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#scenario">Scenario</a> &nbsp;
  <a href="#attack">Attack</a> &nbsp;
  <a href="#analysis">Analysis</a>
</div>

---

<!-- HERO -->
<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Share+Tech+Mono&size=13&duration=3000&pause=1000&color=00E5FF&center=true&vCenter=true&width=600&lines=//+Incident+Documentation;Cybersecurity+Incident+Report;SYN+Flood+DoS+Attack+Analysis;Google+Cybersecurity+Certificate" />
</p>

<h1 align="center">🛡 Cybersecurity Incident Report</h1>

<p align="center">
  A security analyst's investigation into a network disruption at a travel agency's web server,<br/>
  identifying a SYN flood DoS attack and documenting its impact.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google_Cybersecurity_Certificate-00e5ff?style=for-the-badge&logo=google"/>
  <img src="https://img.shields.io/badge/DoS_%2F_SYN_Flood-ff4d6d?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Resolved-39ff14?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/TCP%2FIP_Analysis-ffd60a?style=for-the-badge"/>
</p>

---

<!-- STATUS BAR -->
| 🟢 Status | ⚠️ Attack Type | 🔵 Protocol | 👤 Analyst | 📅 Date |
|-----------|---------------|------------|-----------|---------|
| Resolved | SYN Flood — DoS | TCP / IP | Abdelhamid Beldjouhri | 2026-05-22 |

---

<!-- SCENARIO -->
<h2 id="scenario">📋 Scenario Summary</h2>

You work as a security analyst for a travel agency that advertises sales and promotions on the company's website. Employees regularly access the company's sales webpage to search for vacation packages their customers might like.

One afternoon, you receive an automated alert from your monitoring system indicating a problem with the web server. You attempt to visit the company's website, but receive a **connection timeout error** message in your browser.

Using a **packet sniffer**, you capture a large number of TCP SYN requests coming from an unfamiliar IP address. The web server appears overwhelmed by the volume of incoming traffic and is losing its ability to respond to the abnormally large number of SYN requests. You suspect the server is under attack by a malicious actor.

You take the server offline temporarily, configure the company's firewall to block the suspicious IP address, and prepare this report to alert your manager and discuss next steps.

---

<!-- SECTION 1 -->
<h2 id="attack">🔍 Section 01 — Identify the Type of Attack</h2>

**One potential explanation for the connection timeout error:**

> The web server is being overwhelmed by an abnormally large volume of incoming TCP SYN requests from an unfamiliar IP address, preventing it from responding to legitimate traffic.

---

**The logs show that:**

> A large number of TCP SYN packets are originating from a single, unfamiliar IP address, far exceeding normal traffic levels. The server is losing its ability to respond to these requests as its resources become exhausted by the flood of half-open connections.

---

**This event could be:**

> ![Attack](https://img.shields.io/badge/⚠_SYN_Flood_Attack-Denial_of_Service_(DoS)-ff4d6d?style=flat-square)
>
> A SYN flood attack is a type of Denial of Service (DoS) attack where a malicious actor floods the target server with TCP SYN packets to exhaust its connection resources, preventing it from accepting any legitimate connections.

---

<!-- SECTION 2 -->
<h2 id="analysis">⚙️ Section 02 — How the Attack Is Causing the Website to Malfunction</h2>

### 🤝 The TCP Three-Way Handshake — Normal Operation

| Step | Name | Description |
|------|------|-------------|
| 01 | **SYN — Client initiates** | The client sends a SYN (synchronize) packet to the server to request a new connection. |
| 02 | **SYN-ACK — Server acknowledges** | The server responds with a SYN-ACK packet, reserving resources and acknowledging the connection request. |
| 03 | **ACK — Connection established** | The client sends a final ACK packet back to the server, completing the handshake and opening the connection. |

---

### 💥 What Happens During a SYN Flood Attack

The server receives the flood of SYN packets and responds to each one with a SYN-ACK, reserving memory and connection-table entries for each half-open connection. However, since the attacker never completes the handshake — **the final ACK is never sent** — the server's connection table fills up entirely with dangling half-open entries. This exhausts available resources and prevents the server from accepting any new, legitimate connections.
