<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="보안 취약점 소식: 매일 수집하는 전 세계 보안 취약점" width="100%">
</picture>

**[메일로 받기](https://ai-turn.github.io/security-news/#subscribe)** · [사이트](https://ai-turn.github.io/security-news/) · [날짜별 목록](#날짜별-목록) · [English](README.en.md)

<!-- badges:start -->
[![오늘 42건](https://img.shields.io/badge/%EC%98%A4%EB%8A%98-42%EA%B1%B4-60646c)](news/2026-12-10.md) [![실제 악용 6건](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9-6%EA%B1%B4-ce2c31)](news/2026-12-10.md) [![누적 246건](https://img.shields.io/badge/%EB%88%84%EC%A0%81-246%EA%B1%B4-60646c)](news/) [![갱신 12-10 08:33 KST](https://img.shields.io/badge/%EA%B0%B1%EC%8B%A0-12--10%2008%3A33%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 날짜별로 정리합니다. 실제 공격에 쓰이는 취약점과 위험도가 높은 취약점은 아침마다 메일로 보냅니다.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/#mail"><img src="assets/mail-2026-12-10.png" width="600" alt="12월 10일에 보낸 메일의 윗부분"></a><br>
<em>12월 10일에 보낸 메일</em></p>
<!-- mail:end -->

<!-- title:start -->
## 12월 10일 취약점 목록
<!-- title:end -->

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 10일 새 취약점 42건 가운데 실제 악용 확인 6건, Critical 6건과 점수가 없는 3건입니다. 전체는 [날짜별 목록](news/2026-12-10.md)에 있습니다.

- <img src="https://img.shields.io/badge/9.9-ce2c31" alt="9.9 Critical"> **Microsoft .NET Framework** · 실제 악용 확인<br>조작한 HTTP 요청 경로를 받으면 로그인하지 않은 사람에게 애플리케이션에서 임의 코드를 실행할 기회를 줍니다.<br><sub>[CVE-2026-44816](https://nvd.nist.gov/vuln/detail/CVE-2026-44816)</sub>

- 7.8 **Linux Kernel** · 실제 악용 확인<br>BPF 프로그램을 분리하는 동안 다른 작업이 접근하면 메모리가 손상되어 로컬 사용자가 관리자 권한을 얻을 수 있습니다.<br><sub>[CVE-2026-52910](https://nvd.nist.gov/vuln/detail/CVE-2026-52910)</sub>

- 3.5 **Meta Platforms WhatsApp** · 실제 악용 확인<br>조작한 광고 답장 메시지에 공격자가 지정한 주소의 미디어가 표시되면 사용자 기기의 IP 주소가 공격자에게 노출됩니다.<br><sub>[CVE-2026-23871](https://nvd.nist.gov/vuln/detail/CVE-2026-23871)</sub>

- 점수 없음 **F5 BIG-IP APM** · 실제 악용 확인<br>APM과 VDI 프로필이 설정된 상태에서 조작한 요청을 받으면 로그인하지 않은 사람이 보낸 코드가 실행됩니다.<br><sub>[CVE-2026-145717](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)</sub>

- 점수 없음 **F5 AI Guardrails and Red Team** · 실제 악용 확인<br>기본적으로 꺼진 CAI\_MODERATOR\_ALLOW\_WORKFLOW\_PRIVATE\_URL 설정을 켜면 높은 관리자 권한을 가진 사용자가 내부 네트워크로 HTTP 요청을 보낼 수 있습니다.<br><sub>[CVE-2026-144435](https://nvd.nist.gov/vuln/detail/CVE-2026-144435)</sub>

- 점수 없음 **Cisco Secure Email Gateway** · 실제 악용 확인<br>특정 SMTP 헤더에 코드를 넣은 이메일을 보내면 로그인 없이 서버에서 관리자 권한으로 명령을 실행할 수 있습니다.<br><sub>[CVE-2026-131530](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)</sub>

- <img src="https://img.shields.io/badge/10.0-ce2c31" alt="10.0 Critical"> **@enclave-vm/core**<br>기본 설정에서도 스크립트가 호스트 함수를 얻어 격리된 실행 공간 밖에서 코드를 실행할 수 있습니다.<br><sub>[CVE-2026-129311](https://nvd.nist.gov/vuln/detail/CVE-2026-129311) · 수정 버전: 2.19.0</sub>

- <img src="https://img.shields.io/badge/10.0-ce2c31" alt="10.0 Critical"> **enclave-vm**<br>조작한 반환값이 호스트 함수를 노출해 격리된 공간 밖에서 코드를 실행할 수 있습니다.<br><sub>[CVE-2026-85283](https://nvd.nist.gov/vuln/detail/CVE-2026-85283) · 수정 버전: 2.15.0</sub>

- <img src="https://img.shields.io/badge/9.5-ce2c31" alt="9.5 Critical"> **@circleci/mcp-server-circleci**<br>조작한 파일 이름을 입력하면 CircleCI 작업에서 임의 명령이 실행되며 공유 토큰 원격 설정에서는 로그인도 필요하지 않습니다.<br><sub>[CVE-2026-95856](https://nvd.nist.gov/vuln/detail/CVE-2026-95856) · 수정 버전: 0.16.1</sub>

- <img src="https://img.shields.io/badge/9.3-ce2c31" alt="9.3 Critical"> **zitadel/zitadel**<br>로그인 이름만 알면 비밀번호 확인 전에 다른 사람의 계정에 패스키를 등록해 계정을 탈취할 수 있습니다.<br><sub>[CVE-2026-110796](https://nvd.nist.gov/vuln/detail/CVE-2026-110796) · 수정 버전: 1.80.0-v2.20.0.20260729034556-6fa5c0e66275</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **org.geoserver:gs-main**<br>기본 로그인 유지 키와 관리자 비밀번호의 저장된 요약값을 알면 관리자 로그인 쿠키를 위조할 수 있습니다.<br><sub>[CVE-2026-129245](https://nvd.nist.gov/vuln/detail/CVE-2026-129245) · 수정 버전: 3.0.2, 2.28.6, 2.27.7</sub>

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **org.geoserver:gs-restconfig**<br>REST API 관리자가 웹 애플리케이션 폴더에 실행 가능한 파일을 올려 서버에서 코드를 실행할 수 있습니다.<br><sub>[CVE-2024-35233](https://nvd.nist.gov/vuln/detail/CVE-2024-35233) · 수정 버전: 2.27.6, 2.28.5</sub>

- 점수 없음 **Fortinet**<br>Fortinet이 FortiAnalyzer와 FortiManager의 취약점 1건을 고쳤습니다. 서버가 엉뚱한 주소로 요청을 보내는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-126260](https://nvd.nist.gov/vuln/detail/CVE-2026-126260) · 수정 버전: 7.4.12, 7.6.8, 8.0.1</sub>

- 점수 없음 **TeamViewer**<br>TeamViewer가 Full Client, Host, Quick Support, Portable, Windows ARM Client, Assist AR, Assist AR Smartglasses와 Android TeamViewerSDK의 취약점 1건을 고쳤습니다. 원격에서 코드를 실행할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-125690](https://nvd.nist.gov/vuln/detail/CVE-2026-125690) · 수정 버전: 15.84.7, 15.84.325, 15.84.419 [외 6개](https://www.boho.or.kr/kr/bbs/view.do?searchCnd=&bbsId=B0000133&searchWrd=&menuNo=205020&pageIndex=1&categoryCode=&nttId=73309)</sub>

- 점수 없음 **SAP**<br>SAP가 NetWeaver, ABAP Platform, Web Dispatcher, Gateway, HANA와 Extended Passport의 취약점 7건을 고쳤습니다. 코드를 주입할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-89109](https://nvd.nist.gov/vuln/detail/CVE-2026-89109)</sub>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>한국</td><td>보안 업데이트 권고</td><td align="center" nowrap>3건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>미국</td><td>실제 악용 확인</td><td align="center" nowrap>6건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>미국</td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap>0건</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>오픈소스</td><td>심각도 High 이상</td><td align="center" nowrap>32건</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>일본</td><td>일본 제품 중심</td><td align="center" nowrap>1건</td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치할 때는 원문 권고를 꼭 확인해 주세요.
