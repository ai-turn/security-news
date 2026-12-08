<p align="right"><a href="README.md">한국어</a> | <b>English</b></p>

<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="Security Vulnerability News: security vulnerabilities from around the world, collected daily" width="100%">
</picture>

<!-- badges:start -->
[![New today](https://img.shields.io/badge/New%20today-16-60646c?style=flat-square&labelColor=1c2024)](news/2026-12-08.en.md) [![Actively exploited (KEV)](https://img.shields.io/badge/Actively%20exploited%20%28KEV%29-1-ce2c31?style=flat-square&labelColor=1c2024)](news/2026-12-08.en.md) [![Total](https://img.shields.io/badge/Total-17-60646c?style=flat-square&labelColor=1c2024)](news/) [![Last updated](https://img.shields.io/badge/Last%20updated-2026--12--08%2022%3A42%20KST-60646c?style=flat-square&labelColor=1c2024)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

<a href="https://ai-turn.github.io/security-news/en/#subscribe"><img src="https://img.shields.io/badge/Get%20it%20by%20email-1c2024?style=for-the-badge" alt="Get it by email" width="207"></a>&nbsp;&nbsp;<a href="https://ai-turn.github.io/security-news/en/">View the site</a>

</div>

New vulnerabilities from KISA, CISA, GitHub Advisory and JVN are listed by date every day. The newsletter is sent in Korean.

<!-- title:start -->
## Vulnerabilities for Dec 8
<!-- title:end -->

Actively exploited vulnerabilities (CISA KEV) come first, the rest by CVSS score.

<!-- top:start -->
5 of the 16 new vulnerabilities on Dec 8: 1 actively exploited, 2 Critical and 2 High. The full list is in the [daily list](news/2026-12-08.en.md).

<table>
<tr><th nowrap>Score</th><th>Vulnerability</th></tr>
<tr><td nowrap><img src="https://img.shields.io/badge/9.3-ce2c31?style=flat-square" alt="9.3 Critical"></td><td><b>Microsoft Exchange Server</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-145693">CVE-2026-145693</a> <kbd>Actively exploited</kbd><br>When a user opens a crafted email in Outlook on the web, an attacker can read or send mail as that user.</td></tr>
<tr><td nowrap><img src="https://img.shields.io/badge/9.8-ce2c31?style=flat-square" alt="9.8 Critical"></td><td><b>versity/versitygw</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-64854">CVE-2026-64854</a><br>When LDAP authentication is configured, a crafted access key lets someone extract a user&#x27;s secret key and log in as that user without prior authentication.</td></tr>
<tr><td nowrap><img src="https://img.shields.io/badge/9.2-ce2c31?style=flat-square" alt="9.2 Critical"></td><td><b>openbao/openbao</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-104088">CVE-2026-104088</a><br>Some internal requests can be accepted as login requests, creating tokens that may have permissions attached.</td></tr>
<tr><td nowrap>8.6</td><td><b>nextcloud-mcp-server</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-62970">CVE-2026-62970</a><br>The management API does not check passwords, so anyone who knows a username can change that user&#x27;s permissions and read account information.</td></tr>
<tr><td nowrap>8.2</td><td><b>everos</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-115875">CVE-2026-115875</a><br>A document filename containing a parent or absolute path can place the uploaded file outside the document directory.</td></tr>
</table>
<!-- top:end -->

## Archive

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
