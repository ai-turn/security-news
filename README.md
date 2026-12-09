<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="보안 취약점 소식: 매일 수집하는 전 세계 보안 취약점" width="100%">
</picture>

**[메일로 받기](https://ai-turn.github.io/security-news/#subscribe)** · [사이트](https://ai-turn.github.io/security-news/) · [날짜별 목록](#날짜별-목록) · [English](README.en.md)

<!-- badges:start -->
[![오늘 25건](https://img.shields.io/badge/%EC%98%A4%EB%8A%98-25%EA%B1%B4-60646c)](news/2026-12-09.md) [![실제 악용 0건](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9-0%EA%B1%B4-60646c)](news/2026-12-09.md) [![누적 204건](https://img.shields.io/badge/%EB%88%84%EC%A0%81-204%EA%B1%B4-60646c)](news/) [![갱신 12-09 20:12 KST](https://img.shields.io/badge/%EA%B0%B1%EC%8B%A0-12--09%2020%3A12%20KST-60646c)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 날짜별로 정리합니다. 실제 공격에 쓰이는 취약점과 위험도가 높은 취약점은 아침마다 메일로 보냅니다.

<!-- mail:start -->
<p align="center"><a href="https://ai-turn.github.io/security-news/#mail"><img src="assets/mail-2026-12-09.png" width="600" alt="12월 9일에 보낸 메일의 윗부분"></a><br>
<em>12월 9일에 보낸 메일</em></p>
<!-- mail:end -->

<!-- title:start -->
## 12월 9일 취약점 목록
<!-- title:end -->

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 9일 새 취약점 25건 가운데 Critical 4건과 점수가 없는 2건입니다. 전체는 [날짜별 목록](news/2026-12-09.md)에 있습니다.

- <img src="https://img.shields.io/badge/9.6-ce2c31" alt="9.6 Critical"> **gogs.io/gogs**<br>특수하게 만든 브랜치 이름으로 풀 리퀘스트를 만들면 서버의 지정된 경로에 파일이 기록됩니다.<br><sub>[CVE-2026-82401](https://nvd.nist.gov/vuln/detail/CVE-2026-82401) · 수정 버전: 0.14.4</sub>

- <img src="https://img.shields.io/badge/9.4-ce2c31" alt="9.4 Critical"> **Siemens Mendix OIDC Provider**<br>활성 토큰의 식별자를 알아낸 사람이 검증이 부족한 점을 이용해 계정을 가로챌 수 있습니다.<br><sub>[CVE-2026-124981](https://nvd.nist.gov/vuln/detail/CVE-2026-124981) · 수정 버전: Mendix 9 4.3.0, Mendix 10 6.0.0, Mendix 11 6.0.0</sub>

- <img src="https://img.shields.io/badge/9.2-ce2c31" alt="9.2 Critical"> **Siemens Industrial Edge**<br>Siemens가 Industrial Edge 제품군의 취약점 5건을 공개했습니다. 해제된 메모리에 접근하는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007)</sub>

- <img src="https://img.shields.io/badge/9.1-ce2c31" alt="9.1 Critical"> **mongodb**<br>mongodb+srv:// 연결에서 조작된 DNS 응답을 받으면 데이터베이스 통신이 공격자가 제어하는 서버로 넘어갑니다.<br><sub>[CVE-2026-126837](https://nvd.nist.gov/vuln/detail/CVE-2026-126837) · 수정 버전: 7.8.0</sub>

- 점수 없음 **CISA Malcolm**<br>CISA가 Malcolm의 취약점 10건을 공개했습니다. 로그인 요건을 우회하거나 데이터를 읽고 쓸 수 있는 취약점이 포함되어 있습니다.<br><sub>[CVE-2026-117672](https://nvd.nist.gov/vuln/detail/CVE-2026-117672)</sub>

- 점수 없음 **CEFALY Connected**<br>기기마다 정해진 Bluetooth 연결 PIN이 바뀌지 않아 가까이 있는 사람이 조건에 따라 연결을 가로채거나 기기를 사칭할 수 있습니다.<br><sub>[CVE-2026-3414](https://nvd.nist.gov/vuln/detail/CVE-2026-3414)</sub>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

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
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>한국</td><td>보안 업데이트 권고</td><td align="center" nowrap>1건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>미국</td><td>실제 악용 확인</td><td align="center" nowrap>0건</td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>미국</td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap>7건</td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>오픈소스</td><td>심각도 High 이상</td><td align="center" nowrap>14건</td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>일본</td><td>일본 제품 중심</td><td align="center" nowrap>3건</td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치할 때는 원문 권고를 꼭 확인해 주세요.
