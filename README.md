<p align="right"><b>한국어</b> | <a href="README.en.md">English</a></p>

<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="보안 취약점 소식: 매일 수집하는 전 세계 보안 취약점" width="100%">
</picture>

<!-- badges:start -->
[![오늘 새 취약점](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%EC%B7%A8%EC%95%BD%EC%A0%90-16%EA%B1%B4-60646c?style=flat-square&labelColor=1c2024)](news/2026-12-08.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-1%EA%B1%B4-ce2c31?style=flat-square&labelColor=1c2024)](news/2026-12-08.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-179%EA%B1%B4-60646c?style=flat-square&labelColor=1c2024)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--08%2008%3A31%20KST-60646c?style=flat-square&labelColor=1c2024)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

<a href="https://ai-turn.github.io/security-news/#subscribe"><img src="https://img.shields.io/badge/%F0%9F%93%AC%20%EB%A9%94%EC%9D%BC%EB%A1%9C%20%EB%B0%9B%EA%B8%B0-1c2024?style=for-the-badge" alt="📬 메일로 받기" width="158"></a>

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 날짜별로 정리합니다.

## 최근 취약점 목록

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 8일 새 취약점 16건 중 5건입니다. 전체는 [날짜별 목록](news/2026-12-08.md)에 있습니다.

<table>
<tr><th nowrap>점수</th><th>취약점</th></tr>
<tr><td nowrap>🔴 9.3</td><td><b>Microsoft Exchange Server</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-145693">CVE-2026-145693</a> <kbd>실제 악용 확인</kbd><br>조작된 이메일로 사용자 메일 열람과 발송</td></tr>
<tr><td nowrap>🔴 9.8</td><td><b>versity/versitygw</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-64854">CVE-2026-64854</a><br>조작된 접근 키로 사용자 비밀키 탈취</td></tr>
<tr><td nowrap>🔴 9.2</td><td><b>openbao/openbao</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-104088">CVE-2026-104088</a><br>내부 요청으로 권한이 붙은 토큰 생성</td></tr>
<tr><td nowrap>🟠 8.6</td><td><b>nextcloud-mcp-server</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-62970">CVE-2026-62970</a><br>비밀번호 확인 없이 사용자 권한 변경</td></tr>
<tr><td nowrap>🟠 8.2</td><td><b>everos</b><br><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-115875">CVE-2026-115875</a><br>문서 파일 이름 조작으로 폴더 밖에 저장</td></tr>
</table>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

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
<tr><th nowrap>출처</th><th nowrap>주소</th><th>지역</th><th>수집 범위</th><th nowrap>오늘</th></tr>
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>boho.or.kr</td><td align="center"><kbd>🇰🇷 한국</kbd></td><td>보안 업데이트 권고</td><td align="center" nowrap><img src="https://img.shields.io/badge/1%EA%B1%B4-1c2024?style=flat-square" alt="1건"></td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>cisa.gov</td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>실제 악용 확인</td><td align="center" nowrap><img src="https://img.shields.io/badge/1%EA%B1%B4-1c2024?style=flat-square" alt="1건"></td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>cisa.gov</td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap><img src="https://img.shields.io/badge/0%EA%B1%B4-60646c?style=flat-square" alt="0건"></td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>github.com/advisories</td><td align="center"><kbd>🌐 오픈소스</kbd></td><td>심각도 High 이상</td><td align="center" nowrap><img src="https://img.shields.io/badge/12%EA%B1%B4-1c2024?style=flat-square" alt="12건"></td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>jvndb.jvn.jp</td><td align="center"><kbd>🇯🇵 일본</kbd></td><td>일본 제품 중심</td><td align="center" nowrap><img src="https://img.shields.io/badge/2%EA%B1%B4-1c2024?style=flat-square" alt="2건"></td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치할 때는 원문 권고를 꼭 확인해 주세요.
