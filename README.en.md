<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="Vulnerability Briefing: Check newly disclosed security vulnerabilities, every day." width="100%">
</picture>

**[Get it by email](https://ai-turn.github.io/security-news/en/#subscribe)** · [Site](https://ai-turn.github.io/security-news/en/) · [Daily lists](#daily-lists) · [한국어](README.md)

<!-- badges:start -->
[![Today 26](https://img.shields.io/badge/Today-26-60646c)](news/2026-12-11.en.md) [![Exploited 4](https://img.shields.io/badge/Exploited-4-ce2c31)](news/2026-12-11.en.md) [![Total 110](https://img.shields.io/badge/Total-110-60646c)](news/) [![Updated 12-12 01:30 KST](https://img.shields.io/badge/Updated-12--12%2001%3A30%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

New vulnerabilities from KISA, CISA, GitHub Advisory and JVN are listed by date every day. Actively exploited and high-risk ones go out by email each morning, in Korean.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/en/#mail"><img src="assets/mail-2026-12-11.png" width="600" alt="The top of the Korean email sent on Dec 11"></a><br>
<em>The email sent on Dec 11. Emails are in Korean.</em></p>
<!-- mail:end -->

<!-- title:start -->
## Vulnerabilities for Dec 11
<!-- title:end -->

Actively exploited vulnerabilities (CISA KEV) come first, the rest by CVSS score.

<!-- top:start -->
Of the 26 new vulnerabilities on Dec 11, these come first: 4 actively exploited, 4 Critical, 2 High and 5 with no score. The full list is in the [daily list](news/2026-12-11.en.md).

- <img src="https://img.shields.io/badge/9.6-ce2c31" alt="9.6 Critical"> **Fortinet FortiAnalyzer and FortiManager** · Actively exploited<br>Crafted HTTP or HTTPS requests can run administrative commands on the device without logging in.<br><sub>[CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)</sub>

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **JetBrains TeamCity** · Actively exploited<br>A flaw in build-agent registration lets an unauthenticated user take over an agent, access build secrets, and alter build results.<br><sub>[CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)</sub>

- 8.3 **Palo Alto Networks PAN-OS** · Actively exploited<br>SAML authentication fails to verify cryptographic signatures correctly, letting an unauthenticated user disrupt service or make the firewall send unauthorized requests to internal services.<br><sub>[CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342)</sub>

- 8.1 **Microsoft Windows** · Actively exploited<br>Incorrect path matching can let an unauthenticated user run code over the network when an application uses ASP.NET Forms authentication and configuration-based access restrictions.<br><sub>[CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)</sub>

- <img src="https://img.shields.io/badge/10.0-ce2c31" alt="10.0 Critical"> **Adobe**<br>Adobe fixed seven flaws in ColdFusion. They include flaws that allow code injection.<br><sub>[CVE-2026-130526](https://nvd.nist.gov/vuln/detail/CVE-2026-130526) · Fixed in: 2023.27, 2025.15</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **Sunhillo Sureline**<br>Six flaws were disclosed in Sunhillo Sureline. One lets anyone who can reach the support menu use a shared secret to run commands with root privileges.<br><sub>[CVE-2021-36380](https://nvd.nist.gov/vuln/detail/CVE-2021-36380)</sub>

- No score **Systerel S2OPC**<br>When run as a Discovery Server, the software accepts unauthenticated server registrations, allowing forged discovery entries.<br><sub>[CVE-2026-142466](https://nvd.nist.gov/vuln/detail/CVE-2026-142466) · Fixed in: 1.7.4</sub>

- No score **MQTT Engine, AWS Injector, Azure…**<br>Two flaws were disclosed in five Cirrus Link Solutions products, including MQTT Engine and AWS Injector. One lets anyone who can reach the database port run SQL using an administrator account with an empty password.<br><sub>[CVE-2026-129747](https://nvd.nist.gov/vuln/detail/CVE-2026-129747)</sub>

- No score **Dynon SkyView HDX EFIS**<br>Four flaws were disclosed in Dynon SkyView HDX SV-HDX1100 and SV-HDX800. One lets a local user run commands as root without authentication.<br><sub>[CVE-2026-126927](https://nvd.nist.gov/vuln/detail/CVE-2026-126927)</sub>

- No score **Sungrow Logger1000A**<br>Four flaws were disclosed in Sungrow Logger1000A. One lets a user access the device using publicly known credentials on a management interface.<br><sub>[CVE-2026-125935](https://nvd.nist.gov/vuln/detail/CVE-2026-125935) · Fixed in: LOGGER-SV300.001.00.P065B002</sub>

- No score **CyberPower Systems PowerPanel Business…**<br>CyberPower fixed two flaws in PowerPanel Business. They include a file upload flaw that can allow arbitrary code execution.<br><sub>[CVE-2026-120992](https://nvd.nist.gov/vuln/detail/CVE-2026-120992) · Fixed in: v4.13</sub>
<!-- top:end -->

## Daily lists

<!-- news:start -->
### December 2026

- [Dec 11](news/2026-12-11.en.md): Fortinet FortiAnalyzer and FortiManager and 25 more, including 4 Critical and 16 High
- [Dec 10](news/2026-12-10.en.md): Microsoft .NET Framework and 41 more, including 11 Critical and 24 High
- [Dec 9](news/2026-12-09.en.md): gogs.io/gogs and 24 more, including 4 Critical and 16 High
- [Dec 8](news/2026-12-08.en.md): Microsoft Exchange Server and 15 more, including 3 Critical and 11 High
- [Dec 7](news/2026-12-07.en.md): No new vulnerabilities
- [Dec 6](news/2026-12-06.en.md): tar, 1 vulnerability (High)

Lists before Dec 6 are in Korean: [Korean archive](README.md#날짜별-목록).
<!-- news:end -->

All daily lists are in the [news folder](news/).

## Sources

<details>
<summary>Show the 5 sources</summary>

<!-- sources:start -->
<table>
<tr><th nowrap>Source</th><th nowrap>Region</th><th>Scope</th><th nowrap>Today</th></tr>
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA KrCERT/CC</b></a></td><td nowrap>Korea</td><td>Security update notices</td><td align="center" nowrap>4</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>US</td><td>Actively exploited</td><td align="center" nowrap>4</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA advisories</b></a></td><td nowrap>US</td><td>Industrial control systems and medical devices included</td><td align="center" nowrap>7</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>Open source</td><td>High severity and above</td><td align="center" nowrap>10</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>Japan</td><td>Mostly Japanese products</td><td align="center" nowrap>1</td></tr>
</table>
<!-- sources:end -->

</details>

## Note

Collected and summarized automatically, so details may be wrong or missing. Always check the original advisory before you act.
