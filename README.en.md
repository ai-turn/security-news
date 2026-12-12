<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="Vulnerability Briefing: Check newly disclosed security vulnerabilities, every day." width="100%">
</picture>

**[Get it by email](https://ai-turn.github.io/security-news/en/#subscribe)** · [Site](https://ai-turn.github.io/security-news/en/) · [Daily lists](#daily-lists) · [한국어](README.md)

<!-- badges:start -->
[![Today 35](https://img.shields.io/badge/Today-35-60646c)](news/2026-12-12.en.md) [![Exploited 1](https://img.shields.io/badge/Exploited-1-ce2c31)](news/2026-12-12.en.md) [![Total 145](https://img.shields.io/badge/Total-145-60646c)](news/) [![Updated 12-12 23:10 KST](https://img.shields.io/badge/Updated-12--12%2023%3A10%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

New vulnerabilities from KISA, CISA, GitHub Advisory and JVN are listed by date every day. Actively exploited and high-risk ones go out by email each morning, in Korean.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/en/#mail"><img src="assets/mail-2026-12-12.png" width="600" alt="The top of the Korean email sent on Dec 12"></a><br>
<em>The email sent on Dec 12. Emails are in Korean.</em></p>
<!-- mail:end -->

<!-- title:start -->
## Vulnerabilities for Dec 12
<!-- title:end -->

Actively exploited vulnerabilities (CISA KEV) come first, the rest by CVSS score.

<!-- top:start -->
Of the 35 new vulnerabilities on Dec 12, these come first: 1 actively exploited and 9 Critical. The full list is in the [daily list](news/2026-12-12.en.md).

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **Vite** · Actively exploited<br>A crafted module identifier lets an unauthenticated remote attacker inject and run arbitrary code.<br><sub>[CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)</sub>

- <img src="https://img.shields.io/badge/9.9-ce2c31" alt="9.9 Critical"> **kubeflow/hub**<br>The Istio access policy does not validate tokens, allowing users in other namespaces to read, change, or delete registered models and their files.<br><sub>[CVE-2026-63631](https://nvd.nist.gov/vuln/detail/CVE-2026-63631) · Fixed in: 0.3.11</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **Microsoft.NETCore.App.Runtime.win-arm64**<br>On Windows, a QUIC connection path update can reuse freed memory, allowing remote code execution.<br><sub>[GHSA-xgmw-vgg5-rr4v](https://github.com/advisories/GHSA-xgmw-vgg5-rr4v) · Fixed in: 10.0.16, 11.0.1</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **microsoft.native.quic.msquic.schannel**<br>A QUIC connection path update can reuse freed memory, allowing an unauthorized attacker to run code over a network.<br><sub>[CVE-2026-135352](https://nvd.nist.gov/vuln/detail/CVE-2026-135352) · Fixed in: 2.5.14, 2.6.5</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **spiral/framework**<br>With the default file-based session handler, a crafted session cookie can write a file outside the session directory.<br><sub>[CVE-2026-77402](https://nvd.nist.gov/vuln/detail/CVE-2026-77402) · Fixed in: 3.13.1, 3.17.1</sub>

- <img src="https://img.shields.io/badge/9.4-ce2c31" alt="9.4 Critical"> **Citrix**<br>Citrix fixed 12 flaws in NetScaler SVM, NetScaler ADC, and NetScaler Gateway. They include flaws that write data outside the intended memory area.<br><sub>[CVE-2026-141110](https://nvd.nist.gov/vuln/detail/CVE-2026-141110) · Fixed in: NetScaler SVM 13.1-64.43, 14.1-73.64</sub>

- <img src="https://img.shields.io/badge/9.3-ce2c31" alt="9.3 Critical"> **akuity/kargo**<br>A user allowed to manage project access rules can gain higher privileges by creating or changing resources through the generic API.<br><sub>[CVE-2026-77624](https://nvd.nist.gov/vuln/detail/CVE-2026-77624) · Fixed in: 1.9.10, 1.10.9, 1.11.12</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **GeoServer**<br>The GeoServer team fixed five flaws in GeoServer. They include a flaw that allows code injection.<br><sub>[CVE-2026-129245](https://nvd.nist.gov/vuln/detail/CVE-2026-129245) · Fixed in: 2.27.7, 2.28.6, 3.0.2</sub>

- <img src="https://img.shields.io/badge/9.0-ce2c31" alt="9.0 Critical"> **@circleci/mcp-server-circleci**<br>When request authentication is disabled, someone with network access can forge headers and run code in the organization's CI environment.<br><sub>[CVE-2026-95858](https://nvd.nist.gov/vuln/detail/CVE-2026-95858) · Fixed in: 0.19.2</sub>
<!-- top:end -->

## Daily lists

<!-- news:start -->
### December 2026

- [Dec 12](news/2026-12-12.en.md): Vite and 34 more, including 9 Critical and 25 High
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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA KrCERT/CC</b></a></td><td nowrap>Korea</td><td>Security update notices</td><td align="center" nowrap>2</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>US</td><td>Actively exploited</td><td align="center" nowrap>1</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA advisories</b></a></td><td nowrap>US</td><td>Industrial control systems and medical devices included</td><td align="center" nowrap>0</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>Open source</td><td>High severity and above</td><td align="center" nowrap>29</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>Japan</td><td>Mostly Japanese products</td><td align="center" nowrap>3</td></tr>
</table>
<!-- sources:end -->

</details>

## Note

Collected and summarized automatically, so details may be wrong or missing. Always check the original advisory before you act.
