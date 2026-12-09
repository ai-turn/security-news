<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="Security Vulnerability News: security vulnerabilities from around the world, collected daily" width="100%">
</picture>

**[Get it by email](https://ai-turn.github.io/security-news/en/#subscribe)** · [Site](https://ai-turn.github.io/security-news/en/) · [Daily lists](#daily-lists) · [한국어](README.md)

<!-- badges:start -->
[![Today 42](https://img.shields.io/badge/Today-42-60646c)](news/2026-12-10.en.md) [![Exploited 6](https://img.shields.io/badge/Exploited-6-ce2c31)](news/2026-12-10.en.md) [![Total 84](https://img.shields.io/badge/Total-84-60646c)](news/) [![Updated 12-10 08:33 KST](https://img.shields.io/badge/Updated-12--10%2008%3A33%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

New vulnerabilities from KISA, CISA, GitHub Advisory and JVN are listed by date every day. Actively exploited and high-risk ones go out by email each morning, in Korean.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/en/#mail"><img src="assets/mail-2026-12-10.png" width="600" alt="The top of the Korean email sent on Dec 10"></a><br>
<em>The email sent on Dec 10. Emails are in Korean.</em></p>
<!-- mail:end -->

<!-- title:start -->
## Vulnerabilities for Dec 10
<!-- title:end -->

Actively exploited vulnerabilities (CISA KEV) come first, the rest by CVSS score.

<!-- top:start -->
15 of the 42 new vulnerabilities on Dec 10: 6 actively exploited, 6 Critical and 3 with no score. The full list is in the [daily list](news/2026-12-10.en.md).

- <img src="https://img.shields.io/badge/9.9-ce2c31" alt="9.9 Critical"> **Microsoft .NET Framework** · Actively exploited<br>A crafted HTTP request path lets anyone execute code in an affected application without logging in.<br><sub>[CVE-2026-44816](https://nvd.nist.gov/vuln/detail/CVE-2026-44816)</sub>

- 7.8 **Linux Kernel** · Actively exploited<br>Detaching a BPF program while other tasks still access it can corrupt memory and let a local user gain root privileges.<br><sub>[CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)</sub>

- 3.5 **Meta Platforms WhatsApp** · Actively exploited<br>A crafted ad reply displaying media from an attacker-controlled address exposes the device's IP address to the attacker.<br><sub>[CVE-2026-23871](https://nvd.nist.gov/vuln/detail/CVE-2026-23871)</sub>

- No score **F5 BIG-IP APM** · Actively exploited<br>When APM and a VDI profile are configured, a crafted request lets anyone run code without logging in.<br><sub>[CVE-2026-145717](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)</sub>

- No score **F5 AI Guardrails and Red Team** · Actively exploited<br>When the non-default CAI\_MODERATOR\_ALLOW\_WORKFLOW\_PRIVATE\_URL setting is enabled, a high-level administrator can send HTTP requests to local network services.<br><sub>[CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435)</sub>

- No score **Cisco Secure Email Gateway** · Actively exploited<br>An email with code in certain SMTP headers can run commands as root on the server without authentication.<br><sub>[CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)</sub>

- <img src="https://img.shields.io/badge/10.0-ce2c31" alt="10.0 Critical"> **@enclave-vm/core**<br>Even with default settings, a script can obtain a host function and run code outside its isolated environment.<br><sub>[CVE-2026-129311](https://nvd.nist.gov/vuln/detail/CVE-2026-129311) · Fixed in: 2.19.0</sub>

- <img src="https://img.shields.io/badge/10.0-ce2c31" alt="10.0 Critical"> **enclave-vm**<br>A crafted return value exposes a host function that can be used to run code outside the isolated environment.<br><sub>[CVE-2026-85283](https://nvd.nist.gov/vuln/detail/CVE-2026-85283) · Fixed in: 2.15.0</sub>

- <img src="https://img.shields.io/badge/9.5-ce2c31" alt="9.5 Critical"> **@circleci/mcp-server-circleci**<br>A crafted file name runs arbitrary commands in a CircleCI job, without authentication in shared-token remote deployments.<br><sub>[CVE-2026-95856](https://nvd.nist.gov/vuln/detail/CVE-2026-95856) · Fixed in: 0.16.1</sub>

- <img src="https://img.shields.io/badge/9.3-ce2c31" alt="9.3 Critical"> **zitadel/zitadel**<br>Anyone who knows a login name can register a passkey before password verification and take over that account.<br><sub>[CVE-2026-110796](https://nvd.nist.gov/vuln/detail/CVE-2026-110796) · Fixed in: 1.80.0-v2.20.0.20260729034556-6fa5c0e66275</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **org.geoserver:gs-main**<br>Anyone who knows the default remember-me key and an administrator's stored password digest can forge an administrator login cookie.<br><sub>[CVE-2026-129245](https://nvd.nist.gov/vuln/detail/CVE-2026-129245) · Fixed in: 3.0.2, 2.28.6, 2.27.7</sub>

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **org.geoserver:gs-restconfig**<br>A REST API administrator can upload an executable file to a web application folder and run code on the server.<br><sub>[CVE-2024-35233](https://nvd.nist.gov/vuln/detail/CVE-2024-35233) · Fixed in: 2.27.6, 2.28.5</sub>

- No score **Fortinet**<br>Fortinet fixed one flaw in FortiAnalyzer and FortiManager. The flaw lets the server send requests to unintended addresses.<br><sub>[CVE-2026-126260](https://nvd.nist.gov/vuln/detail/CVE-2026-126260) · Fixed in: 7.4.12, 7.6.8, 8.0.1</sub>

- No score **TeamViewer**<br>TeamViewer fixed one flaw in Full Client, Host, Quick Support, Portable, Windows ARM Client, Assist AR, Assist AR Smartglasses and Android TeamViewerSDK. The flaw allows remote code execution.<br><sub>[CVE-2026-125690](https://nvd.nist.gov/vuln/detail/CVE-2026-125690) · Fixed in: 15.84.7, 15.84.325, 15.84.419 [and 6 more](https://www.boho.or.kr/kr/bbs/view.do?searchCnd=&bbsId=B0000133&searchWrd=&menuNo=205020&pageIndex=1&categoryCode=&nttId=73309)</sub>

- No score **SAP**<br>SAP fixed seven flaws in NetWeaver, ABAP Platform, Web Dispatcher, Gateway, HANA and Extended Passport. They include a code injection flaw.<br><sub>[CVE-2026-89109](https://nvd.nist.gov/vuln/detail/CVE-2026-89109)</sub>
<!-- top:end -->

## Daily lists

<!-- news:start -->
### December 2026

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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA KrCERT/CC</b></a></td><td nowrap>Korea</td><td>Security update notices</td><td align="center" nowrap>3</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>US</td><td>Actively exploited</td><td align="center" nowrap>6</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA advisories</b></a></td><td nowrap>US</td><td>Industrial control systems and medical devices included</td><td align="center" nowrap>0</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>Open source</td><td>High severity and above</td><td align="center" nowrap>32</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>Japan</td><td>Mostly Japanese products</td><td align="center" nowrap>1</td></tr>
</table>
<!-- sources:end -->

</details>

## Note

Collected and summarized automatically, so details may be wrong or missing. Always check the original advisory before you act.
