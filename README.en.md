<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="Security Vulnerability News: security vulnerabilities from around the world, collected daily" width="100%">
</picture>

**[Get it by email](https://ai-turn.github.io/security-news/en/#subscribe)** · [Site](https://ai-turn.github.io/security-news/en/) · [Daily lists](#daily-lists) · [한국어](README.md)

<!-- badges:start -->
[![Today 25](https://img.shields.io/badge/Today-25-60646c)](news/2026-12-09.en.md) [![Exploited 0](https://img.shields.io/badge/Exploited-0-60646c)](news/2026-12-09.en.md) [![Total 42](https://img.shields.io/badge/Total-42-60646c)](news/) [![Updated 12-09 20:12 KST](https://img.shields.io/badge/Updated-12--09%2020%3A12%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

New vulnerabilities from KISA, CISA, GitHub Advisory and JVN are listed by date every day. Actively exploited and high-risk ones go out by email each morning, in Korean.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/en/#mail"><img src="assets/mail-2026-12-09.png" width="600" alt="The top of the Korean email sent on Dec 9"></a><br>
<em>The email sent on Dec 9. Emails are in Korean.</em></p>
<!-- mail:end -->

<!-- title:start -->
## Vulnerabilities for Dec 9
<!-- title:end -->

Actively exploited vulnerabilities (CISA KEV) come first, the rest by CVSS score.

<!-- top:start -->
6 of the 25 new vulnerabilities on Dec 9: 4 Critical and 2 with no score. The full list is in the [daily list](news/2026-12-09.en.md).

- <img src="https://img.shields.io/badge/9.6-ce2c31" alt="9.6 Critical"> **gogs.io/gogs**<br>A pull request using a crafted branch name writes a file to a chosen path on the server.<br><sub>[CVE-2026-82401](https://nvd.nist.gov/vuln/detail/CVE-2026-82401) · Fixed in: 0.14.4</sub>

- <img src="https://img.shields.io/badge/9.4-ce2c31" alt="9.4 Critical"> **Siemens Mendix OIDC Provider**<br>Someone who obtains an active token identifier can exploit inadequate token checks to hijack an account.<br><sub>[CVE-2026-124981](https://nvd.nist.gov/vuln/detail/CVE-2026-124981) · Fixed in: Mendix 9 4.3.0, Mendix 10 6.0.0, Mendix 11 6.0.0</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **Siemens Industrial Edge**<br>Siemens disclosed five flaws in its Industrial Edge products. They include access to memory after it has been freed.<br><sub>[CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007)</sub>

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **mongodb**<br>A crafted DNS response redirects mongodb+srv:// database traffic to an attacker-controlled server.<br><sub>[CVE-2026-126837](https://nvd.nist.gov/vuln/detail/CVE-2026-126837) · Fixed in: 7.8.0</sub>

- No score **CISA Malcolm**<br>CISA disclosed 10 flaws in Malcolm. They include flaws that allow login checks to be bypassed or data to be read and changed.<br><sub>[CVE-2026-117672](https://nvd.nist.gov/vuln/detail/CVE-2026-117672)</sub>

- No score **CEFALY Connected**<br>Each device uses a fixed Bluetooth pairing PIN, which can let a nearby person hijack a connection or impersonate the device under certain conditions.<br><sub>[CVE-2026-3414](https://nvd.nist.gov/vuln/detail/CVE-2026-3414)</sub>
<!-- top:end -->

## Daily lists

<!-- news:start -->
### December 2026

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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA KrCERT/CC</b></a></td><td nowrap>Korea</td><td>Security update notices</td><td align="center" nowrap>1</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>US</td><td>Actively exploited</td><td align="center" nowrap>0</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA advisories</b></a></td><td nowrap>US</td><td>Industrial control systems and medical devices included</td><td align="center" nowrap>7</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>Open source</td><td>High severity and above</td><td align="center" nowrap>14</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>Japan</td><td>Mostly Japanese products</td><td align="center" nowrap>3</td></tr>
</table>
<!-- sources:end -->

</details>

## Note

Collected and summarized automatically, so details may be wrong or missing. Always check the original advisory before you act.
