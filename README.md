<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="보안 취약점 브리핑: 매일, 공개되는 보안 취약점을 확인합니다." width="100%">
</picture>

**[메일로 받기](https://ai-turn.github.io/security-news/#subscribe)** · [사이트](https://ai-turn.github.io/security-news/) · [날짜별 목록](#날짜별-목록) · [English](README.en.md)

<!-- badges:start -->
[![오늘 26건](https://img.shields.io/badge/%EC%98%A4%EB%8A%98-26%EA%B1%B4-60646c)](news/2026-12-11.md) [![실제 악용 4건](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9-4%EA%B1%B4-ce2c31)](news/2026-12-11.md) [![누적 272건](https://img.shields.io/badge/%EB%88%84%EC%A0%81-272%EA%B1%B4-60646c)](news/) [![갱신 12-12 01:30 KST](https://img.shields.io/badge/%EA%B0%B1%EC%8B%A0-12--12%2001%3A30%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 날짜별로 정리합니다. 실제 공격에 쓰이는 취약점과 위험도가 높은 취약점은 아침마다 메일로 보냅니다.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/#mail"><img src="assets/mail-2026-12-11.png" width="600" alt="12월 11일에 보낸 메일의 윗부분"></a><br>
<em>12월 11일에 보낸 메일</em></p>
<!-- mail:end -->

<!-- title:start -->
## 12월 11일 취약점 목록
<!-- title:end -->

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 11일 새 취약점 26건 가운데 실제 악용 4건, Critical 4건, High 2건, 점수가 없는 5건을 먼저 보여 줍니다. 전체는 [날짜별 목록](news/2026-12-11.md)에 있습니다.

- <img src="https://img.shields.io/badge/9.6-ce2c31" alt="9.6 Critical"> **Fortinet FortiAnalyzer and FortiManager** · 실제 악용 확인<br>조작한 HTTP나 HTTPS 요청을 보내면 로그인하지 않고 장치에서 관리자 명령을 실행할 수 있습니다.<br><sub>[CVE-2026-147577](https://nvd.nist.gov/vuln/detail/CVE-2026-147577)</sub>

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **JetBrains TeamCity** · 실제 악용 확인<br>빌드 에이전트를 등록할 때 권한 확인을 우회해 기존 에이전트를 빼앗고 빌드 비밀 정보를 읽거나 결과물을 변조할 수 있습니다.<br><sub>[CVE-2026-136858](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)</sub>

- 8.3 **Palo Alto Networks PAN-OS** · 실제 악용 확인<br>SAML 인증에서 암호 서명을 제대로 확인하지 않아 로그인하지 않은 사람이 서비스를 멈추거나 방화벽이 내부 서비스에 임의 요청을 보내게 할 수 있습니다.<br><sub>[CVE-2026-0342](https://nvd.nist.gov/vuln/detail/CVE-2026-0342)</sub>

- 8.1 **Microsoft Windows** · 실제 악용 확인<br>ASP.NET Forms 인증과 설정 기반 접근 제한을 쓰는 응용 프로그램에서 경로를 잘못 판별해 로그인하지 않은 사람이 네트워크에서 코드를 실행할 수 있습니다.<br><sub>[CVE-2026-105519](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)</sub>

- <img src="https://img.shields.io/badge/10.0-ce2c31" alt="10.0 Critical"> **Adobe**<br>Adobe가 ColdFusion의 취약점 7건을 고쳤습니다. 코드를 주입할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-130526](https://nvd.nist.gov/vuln/detail/CVE-2026-130526) · 수정 버전: 2023.27, 2025.15</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **Sunhillo Sureline**<br>Sunhillo Sureline에서 취약점 6건이 공개되었습니다. 기술 지원 메뉴에 접근하면 공통 비밀값을 이용해 최고 권한으로 명령을 실행할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2021-36380](https://nvd.nist.gov/vuln/detail/CVE-2021-36380)</sub>

- 점수 없음 **Systerel S2OPC**<br>Discovery Server로 실행하면 인증하지 않은 서버 등록을 받아들여 검색 목록에 가짜 항목을 넣을 수 있습니다.<br><sub>[CVE-2026-142466](https://nvd.nist.gov/vuln/detail/CVE-2026-142466) · 수정 버전: 1.7.4</sub>

- 점수 없음 **MQTT Engine, AWS Injector, Azure…**<br>Cirrus Link Solutions의 MQTT Engine과 AWS Injector 등 5개 제품에서 취약점 2건이 공개되었습니다. 비밀번호가 비어 있는 관리자 계정으로 접속해 임의 SQL을 실행할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-129747](https://nvd.nist.gov/vuln/detail/CVE-2026-129747)</sub>

- 점수 없음 **Dynon SkyView HDX EFIS**<br>Dynon SkyView HDX의 SV-HDX1100과 SV-HDX800에서 취약점 4건이 공개되었습니다. 장치에 접근한 사람이 인증 없이 최고 권한으로 명령을 실행할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-126927](https://nvd.nist.gov/vuln/detail/CVE-2026-126927)</sub>

- 점수 없음 **Sungrow Logger1000A**<br>Sungrow Logger1000A에서 취약점 4건이 공개되었습니다. 공개된 인증 정보를 이용해 관리 화면에서 장치에 접근할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-125935](https://nvd.nist.gov/vuln/detail/CVE-2026-125935) · 수정 버전: LOGGER-SV300.001.00.P065B002</sub>

- 점수 없음 **CyberPower Systems PowerPanel Business…**<br>CyberPower가 PowerPanel Business의 취약점 2건을 고쳤습니다. 로그인한 사용자가 파일을 올려 임의 코드를 실행할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-120992](https://nvd.nist.gov/vuln/detail/CVE-2026-120992) · 수정 버전: v4.13</sub>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

- [12월 11일](news/2026-12-11.md): Fortinet FortiAnalyzer and FortiManager 등 26건, 그중 Critical 4건과 High 16건
- [12월 10일](news/2026-12-10.md): Microsoft .NET Framework 등 42건, 그중 Critical 11건과 High 24건
- [12월 9일](news/2026-12-09.md): gogs.io/gogs 등 25건, 그중 Critical 4건과 High 16건
- [12월 8일](news/2026-12-08.md): Microsoft Exchange Server 등 16건, 그중 Critical 3건과 High 11건
- [12월 7일](news/2026-12-07.md): 새 취약점 없음
- [12월 6일](news/2026-12-06.md): tar 1건(High)
- [12월 5일](news/2026-12-05.md): Microsoft Azure API Management (APIM) 등 25건, 그중 Critical 4건과 High 13건
- [12월 4일](news/2026-12-04.md): Acronis Backup 등 22건, 그중 Critical 4건과 High 13건
- [12월 3일](news/2026-12-03.md): Spring 등 39건, 그중 Critical 2건과 High 12건
- [12월 2일](news/2026-12-02.md): HPE 등 52건, 그중 Critical 6건과 High 16건
- [12월 1일](news/2026-12-01.md): TYPO3 CMS 등 24건
<!-- news:end -->

모든 날짜별 목록은 [news 폴더](news/)에 있습니다.

## 수집 출처

<details>
<summary>수집 출처 5곳 보기</summary>

<!-- sources:start -->
<table>
<tr><th nowrap>출처</th><th nowrap>지역</th><th>수집 범위</th><th nowrap>오늘</th></tr>
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>한국</td><td>보안 업데이트 권고</td><td align="center" nowrap>4건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>미국</td><td>실제 악용 확인</td><td align="center" nowrap>4건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>미국</td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap>7건</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>오픈소스</td><td>심각도 High 이상</td><td align="center" nowrap>10건</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>일본</td><td>일본 제품 중심</td><td align="center" nowrap>1건</td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치할 때는 원문 권고를 꼭 확인해 주세요.
