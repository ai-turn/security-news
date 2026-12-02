<div align="center">

<img src="assets/banner.svg" alt="보안 취약점 소식: 국내외 보안 취약점을 매일 아침 한 페이지로 정리합니다" width="100%">

<!-- badges:start -->
[![오늘 새 항목](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%ED%95%AD%EB%AA%A9-46%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-0%EA%B1%B4-6e7681?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-70%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--02-2f81f7?style=flat-square&labelColor=161b22)](https://github.com/ai-turn/security-news/commits/main) [![갱신 주기](https://img.shields.io/badge/%EA%B0%B1%EC%8B%A0%20%EC%A3%BC%EA%B8%B0-%EB%A7%A4%EC%9D%BC%20%EC%98%A4%EC%A0%84%208%EC%8B%9C%2030%EB%B6%84%EC%AF%A4%20%28%ED%95%9C%EA%B5%AD%20%EC%8B%9C%EA%B0%84%29-6e7681?style=flat-square&labelColor=161b22)](#읽는-법)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 아침 한 페이지로 모읍니다.

## 오늘 주목할 취약점

<!-- top:start -->
12월 2일 공개 46건 중 상위 5건 · [전체 보기](news/2026-12-02.md)

| 점수 | CVE | 대상 | 요약 | 출처 |
|---|---|---|---|---|
| 🔴 9.3 | [CVE-2026-128050](https://nvd.nist.gov/vuln/detail/CVE-2026-128050) | [Nextgen Healthcare Mirth Connect](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01) | 기본 관리자 계정 등으로 스크립트 실행과 서버 사칭 가능 | CISA 권고 |
| 🔴 9.1 | [CVE-2026-140016](https://nvd.nist.gov/vuln/detail/CVE-2026-140016) | [websocket-driver](https://github.com/advisories/GHSA-pf93-24xc-xgxc) | draft75·draft76 연결에 조작된 메시지를 보내면 메시지… | GitHub Advisory |
| 🟠 8.8 | [CVE-2026-125130](https://nvd.nist.gov/vuln/detail/CVE-2026-125130) | [OFFIS DCMTK (DICOM Toolkit)](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-02) | 읽기 전용 저장소 객체를 인증 없이 삭제·교체해 무결성과 가용성 저해… | CISA 권고 |
| 🟠 8.7 | [CVE-2026-80466](https://nvd.nist.gov/vuln/detail/CVE-2026-80466) | [WAGO OS Linux](https://www.cisa.gov/news-events/ics-advisories/icsa-26-335-01) | 낮은 권한으로 셸 명령 주입 및 PROFIBUS 설정 변경 가능 | CISA 권고 |
| 🟠 8.7 | [CVE-2026-140095](https://nvd.nist.gov/vuln/detail/CVE-2026-140095) | [semver](https://github.com/advisories/GHSA-3qgw-g8j9-rcg4) | 긴 숫자 없는 빌드 메타데이터 처리 시 정규식 역추적으로 서비스 지연… | GitHub Advisory |
<!-- top:end -->

순서: 실제 악용 확인(CISA KEV) → CVSS 점수 높은 순

## 읽는 법

| 표시 | 뜻 |
|---|---|
| 🔴 | Critical, CVSS 9.0 이상 |
| 🟠 | High, 7.0 이상 |
| 🟡 | Medium, 4.0 이상 |
| ⚪ | Low 또는 점수 없음 |

- 점수: CVSS 기본 점수(v4.0 우선, 없으면 v3.1·v3.0). 출처 피드, CVE.org, NVD 순으로 찾습니다.
- CVE가 여러 개인 항목은 가장 높은 점수를 씁니다.
- 날짜별 파일 안에서는 출처별로 나누고 출처마다 점수 높은 순으로 15건까지 싣습니다.
- 여러 출처에 같은 CVE가 나오면 한 항목으로 합칩니다. 이미 실린 취약점은 다시 싣지 않습니다.
- 갱신: 매일 오전 8시 30분쯤(한국 시간)

## 지난 소식

<!-- news:start -->
### 2026년 12월

- [12월 2일](news/2026-12-02.md): 🔴 3 · 🟠 15 · 총 46건 · 대표 Nextgen Healthcare Mirth Connect
- [12월 1일](news/2026-12-01.md): 총 24건 · 대표 TYPO3 CMS
<!-- news:end -->

전체 파일: [news](news/)

## 출처

| 출처 | 범위 |
|---|---|
| [KISA 보호나라](https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&bbsId=B0000133) | 국내 보안 업데이트 권고 |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 실제 공격에 쓰인 취약점 |
| [CISA 보안 권고](https://www.cisa.gov/news-events/cybersecurity-advisories) | 미국 CISA 권고(산업제어시스템, 의료기기 포함) |
| [GitHub Advisory](https://github.com/advisories) | 오픈소스 패키지, high 이상 |
| [JVN iPedia](https://jvndb.jvn.jp/en/) | 일본 제품 중심 |

## 뉴스레터

이메일 구독 준비 중: [Buttondown](https://buttondown.com/ai-turn)

## 주의

자동 수집·요약이라 틀리거나 빠진 내용이 있을 수 있습니다. 조치 전에 원문 권고를 확인하세요.
