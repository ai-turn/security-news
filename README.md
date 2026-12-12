<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="보안 취약점 브리핑: 매일, 공개되는 보안 취약점을 확인합니다." width="100%">
</picture>

**[메일로 받기](https://ai-turn.github.io/security-news/#subscribe)** · [사이트](https://ai-turn.github.io/security-news/) · [날짜별 목록](#날짜별-목록) · [English](README.en.md)

<!-- badges:start -->
[![오늘 35건](https://img.shields.io/badge/%EC%98%A4%EB%8A%98-35%EA%B1%B4-60646c)](news/2026-12-12.md) [![실제 악용 1건](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9-1%EA%B1%B4-ce2c31)](news/2026-12-12.md) [![누적 307건](https://img.shields.io/badge/%EB%88%84%EC%A0%81-307%EA%B1%B4-60646c)](news/) [![갱신 12-13 00:20 KST](https://img.shields.io/badge/%EA%B0%B1%EC%8B%A0-12--13%2000%3A20%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 날짜별로 정리합니다. 실제 공격에 쓰이는 취약점과 위험도가 높은 취약점은 아침마다 메일로 보냅니다.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/#mail"><img src="assets/mail-2026-12-12.png" width="600" alt="12월 12일에 보낸 메일의 윗부분"></a><br>
<em>12월 12일에 보낸 메일</em></p>
<!-- mail:end -->

<!-- title:start -->
## 12월 12일 취약점 목록
<!-- title:end -->

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 12일 새 취약점 35건 가운데 실제 악용 1건, Critical 9건을 먼저 보여 줍니다. 전체는 [날짜별 목록](news/2026-12-12.md)에 있습니다.

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **Vite** · 실제 악용 확인<br>조작한 모듈 식별자를 사용하면 로그인하지 않은 사람도 코드를 삽입해 임의 코드를 실행할 수 있습니다.<br><sub>[CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)</sub>

- <img src="https://img.shields.io/badge/9.9-ce2c31" alt="9.9 Critical"> **kubeflow/hub**<br>Istio 접근 정책이 토큰을 확인하지 않아 다른 네임스페이스에서도 등록된 모델과 관련 파일에 접근할 수 있습니다.<br><sub>[CVE-2026-63631](https://nvd.nist.gov/vuln/detail/CVE-2026-63631) · 수정 버전: 0.3.11</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **Microsoft.NETCore.App.Runtime.win-arm64**<br>Windows에서 QUIC 연결 경로를 바꿀 때 이미 해제한 메모리를 다시 사용하는 취약점이 있어 원격에서 코드를 실행할 수 있습니다.<br><sub>[GHSA-xgmw-vgg5-rr4v](https://github.com/advisories/GHSA-xgmw-vgg5-rr4v) · 수정 버전: 10.0.16, 11.0.1</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **microsoft.native.quic.msquic.schannel**<br>QUIC 연결 경로를 바꿀 때 이미 해제한 메모리를 다시 사용하는 취약점이 있어 네트워크에서 코드를 실행할 수 있습니다.<br><sub>[CVE-2026-135352](https://nvd.nist.gov/vuln/detail/CVE-2026-135352) · 수정 버전: 2.5.14, 2.6.5</sub>

- <img src="https://img.shields.io/badge/9.8-ce2c31" alt="9.8 Critical"> **spiral/framework**<br>기본 파일 세션 설정에서 조작한 세션 쿠키를 보내면 지정한 세션 디렉터리 밖에 파일이 쓰입니다.<br><sub>[CVE-2026-77402](https://nvd.nist.gov/vuln/detail/CVE-2026-77402) · 수정 버전: 3.13.1, 3.17.1</sub>

- <img src="https://img.shields.io/badge/9.4-ce2c31" alt="9.4 Critical"> **Citrix**<br>Citrix가 NetScaler SVM과 NetScaler ADC, NetScaler Gateway의 취약점 12건을 고쳤습니다. 정해진 메모리 범위 밖에 데이터를 쓰는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-141110](https://nvd.nist.gov/vuln/detail/CVE-2026-141110) · 수정 버전: NetScaler SVM 13.1-64.43, 14.1-73.64</sub>

- <img src="https://img.shields.io/badge/9.3-ce2c31" alt="9.3 Critical"> **akuity/kargo**<br>프로젝트에서 접근 권한을 관리하는 사용자가 일반 리소스 생성이나 수정 기능을 이용하면 자신에게 더 높은 권한을 줄 수 있습니다.<br><sub>[CVE-2026-77624](https://nvd.nist.gov/vuln/detail/CVE-2026-77624) · 수정 버전: 1.9.10, 1.10.9, 1.11.12</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **GeoServer**<br>GeoServer 개발팀이 GeoServer의 취약점 5건을 고쳤습니다. 코드를 삽입할 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-129245](https://nvd.nist.gov/vuln/detail/CVE-2026-129245) · 수정 버전: 2.27.7, 2.28.6, 3.0.2</sub>

- <img src="https://img.shields.io/badge/9.0-ce2c31" alt="9.0 Critical"> **@circleci/mcp-server-circleci**<br>요청 인증을 끈 원격 설정에서는 네트워크에 접근할 수 있는 사람이 헤더를 조작해 조직의 CI 환경에서 코드를 실행할 수 있습니다.<br><sub>[CVE-2026-95858](https://nvd.nist.gov/vuln/detail/CVE-2026-95858) · 수정 버전: 0.19.2</sub>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

- [12월 12일](news/2026-12-12.md): Vite 등 35건, 그중 Critical 9건과 High 25건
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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>한국</td><td>보안 업데이트 권고</td><td align="center" nowrap>2건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>미국</td><td>실제 악용 확인</td><td align="center" nowrap>1건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>미국</td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap>0건</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>오픈소스</td><td>심각도 High 이상</td><td align="center" nowrap>29건</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>일본</td><td>일본 제품 중심</td><td align="center" nowrap>3건</td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치할 때는 원문 권고를 꼭 확인해 주세요.
