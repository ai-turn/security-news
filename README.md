<div align="center">

<img src="assets/banner.svg" alt="보안 취약점 소식: 국내외 보안 취약점을 매일 아침 한 페이지로 정리합니다" width="100%">

<!-- badges:start -->
[![오늘 새 항목](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%ED%95%AD%EB%AA%A9-46%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-0%EA%B1%B4-6e7681?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-70%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--02-2f81f7?style=flat-square&labelColor=161b22)](https://github.com/ai-turn/security-news/commits/main) [![갱신 주기](https://img.shields.io/badge/%EA%B0%B1%EC%8B%A0%20%EC%A3%BC%EA%B8%B0-%EB%A7%A4%EC%9D%BC%20%EC%98%A4%EC%A0%84%208%EC%8B%9C%2030%EB%B6%84%EC%AF%A4%20%28%ED%95%9C%EA%B5%AD%20%EC%8B%9C%EA%B0%84%29-6e7681?style=flat-square&labelColor=161b22)](#읽는-법)
<!-- badges:end -->

</div>

KISA 보호나라, CISA, GitHub Advisory Database, JVN iPedia에 새로 공개된 취약점을 매일 모아 짧은 한국어 요약과 함께 싣습니다. 여러 곳에서 다룬 취약점은 CVE 번호를 기준으로 하나로 합칩니다.

## 오늘 주목할 취약점

<!-- top:start -->
12월 2일에 새로 공개된 46건 가운데 먼저 확인할 항목입니다. [전체 목록 보기](news/2026-12-02.md)

| CVE | 대상 | 한 줄 요약 | 출처 |
|---|---|---|---|
| [CVE-2026-140016](https://nvd.nist.gov/vuln/detail/CVE-2026-140016) | [websocket-driver](https://github.com/advisories/GHSA-pf93-24xc-xgxc) | Ruby용 websocket-driver에서 인증되지 않은 원격 공격자가 draft75 또는 draft76 WebSocket… | GitHub Advisory |
| [CVE-2026-128050](https://nvd.nist.gov/vuln/detail/CVE-2026-128050) | [Nextgen Healthcare Mirth Connect](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01) | Nextgen Healthcare Mirth Connect 4.7.0 미만과 BridgeLink 26.3.1 미만에서… | CISA 권고 |
| [CVE-2026-125130](https://nvd.nist.gov/vuln/detail/CVE-2026-125130) | [OFFIS DCMTK (DICOM Toolkit)](https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-02) | OFFIS DCMTK Toolkit 3.5.4부터 3.7.0까지에서 인증되지 않은 공격자가 저장된 객체를 삭제하거나 교체해… | CISA 권고 |
| [CVE-2026-80466](https://nvd.nist.gov/vuln/detail/CVE-2026-80466) | [WAGO OS Linux](https://www.cisa.gov/news-events/ics-advisories/icsa-26-335-01) | CC100, Edge Controller, PFC100 G2, PFC200 G2, TP600, WP400에 설치된 WAGO… | CISA 권고 |
| [CVE-2026-140234](https://nvd.nist.gov/vuln/detail/CVE-2026-140234) | [tar](https://github.com/advisories/GHSA-wpwg-r92p-fjjh) | node-tar 7.5.22에서 NUL 바이트가 포함된 이름을 불완전하게 처리해 비동기 압축 해제 중 프로세스가 중단되거나… | GitHub Advisory |
<!-- top:end -->

실제 악용이 확인된 취약점(CISA KEV)을 가장 먼저 싣고, 이어서 심각도 critical, KISA 공지 순으로 고릅니다.

## 지난 소식

<!-- news:start -->
### 2026년 12월

- [12월 2일](news/2026-12-02.md): websocket-driver 외 45건
- [12월 1일](news/2026-12-01.md): TYPO3 CMS 외 23건
<!-- news:end -->

날짜별 파일은 [news](news/) 폴더에 모두 있습니다.

## 출처

| 출처 | 다루는 내용 |
|---|---|
| [KISA 보호나라](https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&bbsId=B0000133) | 국내에서 널리 쓰는 제품의 보안 업데이트 권고 |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 실제 공격에 악용된 것으로 확인된 취약점 |
| [CISA 보안 권고](https://www.cisa.gov/news-events/cybersecurity-advisories) | 미국 CISA의 보안 권고(산업제어시스템, 의료기기 포함) |
| [GitHub Advisory](https://github.com/advisories) | 심각도 high 이상인 오픈소스 패키지 취약점 |
| [JVN iPedia](https://jvndb.jvn.jp/en/) | 일본 제품을 주로 다루는 취약점 데이터베이스 |

## 읽는 법

매일 오전 8시 30분쯤(한국 시간) 그날의 파일이 올라옵니다. 파일 안에서는 출처별로 나누어 심각도가 높은 것부터 15건까지 싣습니다.

- **제목**: 누르면 원문 권고로 이동합니다.
- **CVE**: 누르면 NVD 상세 페이지로 이동합니다.
- **요약**: 영향받는 제품과 대응 방법을 한두 문장으로 정리했습니다.
- **관련 출처**: 같은 취약점을 다룬 다른 출처의 링크입니다.

지난 소식에 이미 실린 취약점은 다시 싣지 않습니다.

## 뉴스레터 구독

**준비 중**: 이메일 구독은 아직 열리지 않았습니다.

- [이메일로 매일 받아보기 (준비 중)](https://buttondown.com/ai-turn)

## 알려 드립니다

공개된 출처의 정보를 자동으로 모으고 요약도 자동으로 만들기 때문에 틀리거나 빠진 내용이 있을 수 있습니다. 조치하기 전에 반드시 원문 권고를 확인해 주세요.
