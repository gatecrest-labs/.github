<div align="center">

<img src="assets/logos/gatecrest-labs-logo.svg" width="280" alt="Gatecrest Labs" />

<sub>A portfolio of firewall-engineering tools built on Fortinet FortiManager / FortiAnalyzer, Check Point Provider-1 and F5 BIG-IP</sub>

</div>

<br/>

Gatecrest Labs isn't a company — it's a name for a set of tools built to explore what
AI-assisted workflows look like for firewall engineers: dashboards, reporting, and
AI-driven rule review and design, working against FortiManager/FortiAnalyzer,
Check Point Provider-1 and F5 BIG-IP.

<br/>

<table align="center">
<tr>
<td align="center" valign="top" width="20%">
<img src="assets/logos/4thealth-mark.svg" width="72" alt="4tHealth" /><br/>
<b>4tHealth</b><br/>
<sub>Fabric health dashboard</sub><br/><br/><br/>
<a href="https://github.com/gatecrest-labs/4thealth">View repo →</a>
</td>
<td align="center" valign="top" width="20%">
<img src="assets/logos/4tlog-mark.svg" width="72" alt="4tLog" /><br/>
<b>4tLog</b><br/>
<sub>Pulling log files from FortiAnalyzer</sub><br/><br/>
<a href="https://github.com/gatecrest-labs/4tLog">View repo →</a>
</td>
<td align="center" valign="top" width="20%">
<img src="assets/logos/4tanalyst-mark.svg" width="72" alt="4tAnalyst" /><br/>
<b>4tAnalyst</b><br/>
<sub>AI-assisted rule request review</sub><br/><br/>
<a href="https://github.com/gatecrest-labs/4tAnalyst">View repo →</a>
</td>
<td align="center" valign="top" width="20%">
<img src="assets/logos/4thealthplus-mark.svg" width="72" alt="4tHealth+" /><br/>
<b>4tHealth+</b><br/>
<sub>Health + policy hygiene + AI rule design</sub><br/><br/>
<a href="https://github.com/gatecrest-labs/4thealth-plus">View repo →</a>
</td>
<td align="center" valign="top" width="20%">
<img src="assets/logos/4texecutive-mark.svg" width="72" alt="4tExecutive" /><br/>
<b>4tExecutive</b><br/>
<sub>Executive rollup dashboard</sub><br/><br/><br/>
<a href="https://github.com/gatecrest-labs/4tExecutive">View repo →</a>
</td>
</tr>
</table>

<table align="center">
<tr>
<td align="center" valign="top" width="20%">
<img src="assets/logos/chkhealth-mark.svg" width="72" alt="chkHealth" /><br/>
<b>chkHealth</b><br/>
<sub>Provider-1 health dashboard</sub><br/><br/><br/>
<a href="https://github.com/gatecrest-labs/chkHealth">View repo →</a>
</td>
<td align="center" valign="top" width="20%">
<img src="assets/logos/f5health-mark.svg" width="72" alt="f5Health" /><br/>
<b>f5Health</b><br/>
<sub>BIG-IP health dashboard</sub><br/><br/><br/>
<sub>Coming soon</sub>
</td>
<td align="center" valign="top" width="20%">
<img src="assets/logos/mcpgateway-mark.svg" width="72" alt="mcpGateway" /><br/>
<b>mcpGateway</b><br/>
<sub>One read-only MCP server for the suite</sub><br/><br/>
<a href="https://github.com/gatecrest-labs/mcp-gateway">View repo →</a>
</td>
</tr>
</table>

<br/>

## About the suite

| | |
|---|---|
| **4tHealth** | Fabric health dashboard for FortiManager-managed devices. |
| **4tLog** | Pulls and browses log files from FortiAnalyzer (7.4.x and 7.6.x). |
| **4tAnalyst** | AI assistant for reviewing Fortinet/FortiManager firewall change requests. |
| **4tHealth+** | Read-only network operations dashboard for FortiGate/FortiManager — health monitoring, policy hygiene, CIS device audits, and change validation, with AI-assisted rule design added on top. |
| **4tExecutive** | Read-only executive dashboard that rolls up metrics from the other tools into one view, without giving executives access to the operational tools themselves. |
| **chkHealth** | Health dashboard for Check Point Provider-1/MDM-managed environments — the 4tHealth concept applied to Check Point instead of Fortinet. |
| **f5Health** | Read-only health dashboard for F5 BIG-IP: HA and sync, virtual servers, pools, certificate expiry and advisory matches. Private while it's tested against a lab BIG-IP. |
| **mcpGateway** | One read-only MCP server in front of 4tLog, 4tHealth, 4tHealth+, chkHealth and f5Health, so Claude can ask them all through a single connection. |

4tHealth+ is a newer, more capable sibling to 4tHealth and 4tLog, not a replacement for
either. 4tExecutive sits a layer above all three, aggregating their data rather than
duplicating it, and now rolls up chkHealth and f5Health too. chkHealth and f5Health are
separate lineages built for Check Point Provider-1 and F5 BIG-IP rather than FortiManager.

## Stack notes

Built around the Fortinet FortiManager / FortiAnalyzer API, with 4tAnalyst and 4tHealth+
using an LLM via MCP to review and draft rule changes before they ever reach a human
reviewer. chkHealth is built around the Check Point Provider-1/MDM API instead, and
f5Health around the BIG-IP iControl REST API.

4tAnalyst, chkHealth and f5Health also ship as Claude Code plugins: read-only tools and
skills that let Claude answer questions about rule requests, gateways and BIG-IP devices
without being able to change them. mcpGateway brings the apps' own read-only APIs together in
one MCP server, without holding any device credentials. chkHealth, f5Health, 4tLog and
mcpGateway have demo modes, so they can be tried on synthetic data without a lab.

<br/>

<div align="center">
<sub>This is a personal portfolio project — not affiliated with or endorsed by Fortinet, Check Point or F5.</sub>
</div>
