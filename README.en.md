<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="Security Vulnerability News: security vulnerabilities from around the world, collected daily" width="100%">
</picture>

**[Get it by email](https://ai-turn.github.io/security-news/en/#subscribe)** · [Site](https://ai-turn.github.io/security-news/en/) · [Daily lists](#daily-lists) · [한국어](README.md)

<!-- badges:start -->
[![Today 16](https://img.shields.io/badge/Today-16-60646c)](news/2026-12-08.en.md) [![Exploited 1](https://img.shields.io/badge/Exploited-1-ce2c31)](news/2026-12-08.en.md) [![Total 17](https://img.shields.io/badge/Total-17-60646c)](news/) [![Updated 12-09 06:31 KST](https://img.shields.io/badge/Updated-12--09%2006%3A31%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

New vulnerabilities from KISA, CISA, GitHub Advisory and JVN are listed by date every day. Actively exploited and high-risk ones go out by email each morning, in Korean.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/en/#mail"><img src="assets/mail-2026-12-08.png" width="600" alt="The top of the Korean email sent on Dec 8"></a><br>
<em>The email sent on Dec 8. Emails are in Korean.</em></p>
<!-- mail:end -->

<!-- title:start -->
## Vulnerabilities for Dec 8
<!-- title:end -->

Actively exploited vulnerabilities (CISA KEV) come first, the rest by CVSS score.

<!-- top:start -->
5 of the 16 new vulnerabilities on Dec 8: 1 actively exploited, 2 Critical and 2 High. The full list is in the [daily list](news/2026-12-08.en.md).

- <img src="https://img.shields.io/badge/9.3-ce2c31" alt="9.3 Critical"> **Microsoft Exchange Server** · Actively exploited<br>When a user opens a crafted email in Outlook on the web, an attacker can read or send mail as that user.<br><sub>[CVE-2026-145693](https://nvd.nist.gov/vuln/detail/CVE-2026-145693)</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **versity/versitygw**<br>When LDAP authentication is configured, a crafted access key lets someone extract a user's secret key and log in as that user without prior authentication.<br><sub>[CVE-2026-64854](https://nvd.nist.gov/vuln/detail/CVE-2026-64854) · Fixed in: 1.7.0</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **openbao/openbao**<br>Some internal requests can be accepted as login requests, creating tokens that may have permissions attached.<br><sub>[CVE-2026-104088](https://nvd.nist.gov/vuln/detail/CVE-2026-104088) · Fixed in: v2 2.6.2</sub>

- 8.6 **nextcloud-mcp-server**<br>The management API does not check passwords, so anyone who knows a username can change that user's permissions and read account information.<br><sub>[CVE-2026-62970](https://nvd.nist.gov/vuln/detail/CVE-2026-62970) · Fixed in: 0.126.4</sub>

- 8.2 **everos**<br>A document filename containing a parent or absolute path can place the uploaded file outside the document directory.<br><sub>[CVE-2026-115875](https://nvd.nist.gov/vuln/detail/CVE-2026-115875) · Fixed in: 1.1.4, 1.2.1</sub>
<!-- top:end -->

## Daily lists

<!-- news:start -->
### December 2026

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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA KrCERT/CC</b></a></td><td nowrap>Korea</td><td>Security update notices</td><td align="center" nowrap>1</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>US</td><td>Actively exploited</td><td align="center" nowrap>1</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA advisories</b></a></td><td nowrap>US</td><td>Industrial control systems and medical devices included</td><td align="center" nowrap>0</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>Open source</td><td>High severity and above</td><td align="center" nowrap>12</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>Japan</td><td>Mostly Japanese products</td><td align="center" nowrap>2</td></tr>
</table>
<!-- sources:end -->

</details>

## Note

Collected and summarized automatically, so details may be wrong or missing. Always check the original advisory before you act.
