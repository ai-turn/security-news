<div align="center">

<img src="assets/banner.svg" alt="보안 취약점 소식: 국내외 보안 취약점을 매일 아침 한 페이지로 정리합니다" width="100%">

<!-- badges:start -->
[![오늘 새 취약점](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%EC%B7%A8%EC%95%BD%EC%A0%90-46%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-0%EA%B1%B4-6e7681?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-70%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--02%2014%3A35%20KST-2f81f7?style=flat-square&labelColor=161b22)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 아침 날짜별 파일 하나로 정리합니다.

## 최근 취약점 목록

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 2일 새 취약점 46건 중 5건 · [전체 목록](news/2026-12-02.md)

| 점수 | CVE | 대상 | 요약 | 출처 |
|---|---|---|---|---|
| 🔴 9.3 | [CVE-2026-128050](https://nvd.nist.gov/vuln/detail/CVE-2026-128050) | [Nextgen Healthcare Mirth Connect](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01) | 기본 관리자 계정으로 임의 스크립트 실행 | CISA 권고 |
| 🔴 9.1 | [CVE-2026-140016](https://nvd.nist.gov/vuln/detail/CVE-2026-140016) | [websocket-driver](https://github.com/advisories/GHSA-pf93-24xc-xgxc) | 구형 연결에 조작된 바이트를 보내 서버 중단 | GitHub Advisory |
| 🟠 8.8 | [CVE-2026-125130](https://nvd.nist.gov/vuln/detail/CVE-2026-125130) | [OFFIS DCMTK (DICOM Toolkit)](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-02) | 읽기 전용 저장소 객체 삭제와 교체 가능 | CISA 권고 |
| 🟠 8.7 | [CVE-2026-80466](https://nvd.nist.gov/vuln/detail/CVE-2026-80466) | [WAGO OS Linux](https://www.cisa.gov/news-events/ics-advisories/icsa-26-335-01) | 라우팅 매개변수에 셸 명령 삽입 가능 | CISA 권고 |
| 🟠 8.7 | [CVE-2026-140095](https://nvd.nist.gov/vuln/detail/CVE-2026-140095) | [semver](https://github.com/advisories/GHSA-3qgw-g8j9-rcg4) | 긴 빌드 메타데이터로 정규식 지연 가능 | GitHub Advisory |
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

- [12월 2일](news/2026-12-02.md): Nextgen Healthcare Mirth Connect 등 46건 · 🔴 Critical 3 · 🟠 High 15
- [12월 1일](news/2026-12-01.md): TYPO3 CMS 등 24건
<!-- news:end -->

모든 파일은 [news 폴더](news/)에 있습니다.

## 수집 출처

| 출처 | 수집 범위 |
|---|---|
| [KISA 보호나라](https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&bbsId=B0000133) | 국내 보안 업데이트 권고 |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 실제 악용이 확인된 취약점 |
| [CISA 보안 권고](https://www.cisa.gov/news-events/cybersecurity-advisories) | 미국 CISA 보안 권고, 산업제어시스템과 의료기기 포함 |
| [GitHub Advisory](https://github.com/advisories) | 오픈소스 패키지, 심각도 High 이상 |
| [JVN iPedia](https://jvndb.jvn.jp/en/) | 주로 일본 제품 |

## 메일로 받기

메일 구독은 아직 열지 않았습니다. 구독을 열면 [Buttondown](https://buttondown.com/ai-turn)에서 신청할 수 있습니다.

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치하기 전에 원문 권고를 확인하세요.
