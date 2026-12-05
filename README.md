<div align="center">

<picture>
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-mobile-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
<img src="assets/banner.svg" alt="보안 취약점 소식: 국내외 공개 취약점을 매일 아침 한국어로 정리합니다" width="100%">
</picture>

<!-- badges:start -->
[![오늘 새 취약점](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%EC%B7%A8%EC%95%BD%EC%A0%90-25%EA%B1%B4-0969da?style=flat-square&labelColor=161b22)](news/2026-12-05.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-3%EA%B1%B4-cf222e?style=flat-square&labelColor=161b22)](news/2026-12-05.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-162%EA%B1%B4-0969da?style=flat-square&labelColor=161b22)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--05%2022%3A06%20KST-0969da?style=flat-square&labelColor=161b22)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

<a href="https://ai-turn.github.io/security-news/#subscribe"><img src="https://img.shields.io/badge/%F0%9F%93%AC%20%EB%A9%94%EC%9D%BC%EB%A1%9C%20%EB%B0%9B%EA%B8%B0-0969da?style=for-the-badge" alt="📬 메일로 받기" width="158"></a>

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 아침 날짜별 파일 하나로 정리합니다.

## 최근 취약점 목록

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 5일 새 취약점 25건 중 5건 · [전체 목록](news/2026-12-05.md)

<table>
<tr><th nowrap>점수</th><th nowrap>CVE</th><th>대상</th><th width="40%">요약</th><th nowrap>출처</th></tr>
<tr><td nowrap>🔴 9.8</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-139934">CVE-2026-139934</a></td><td>Microsoft Azure API Management<br><kbd>실제 악용 확인</kbd></td><td>로그인 없이 비밀 정보 관리 작업 실행</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-139934" title="CISA KEV">↗</a></td></tr>
<tr><td nowrap>🔴 9.3</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-80325">CVE-2026-80325</a></td><td>Ping Identity PingIDM<br><kbd>실제 악용 확인</kbd></td><td>정책 검증 기능으로 서버에서 스크립트 실행</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-80325" title="CISA KEV">↗</a></td></tr>
<tr><td nowrap>🔴 9.4</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-68548">CVE-2026-68548</a></td><td>xyproto/algernon</td><td>경로 대소문자를 바꿔 보호된 파일에 접근</td><td nowrap><a href="https://github.com/advisories/GHSA-vm84-8c4p-64hx" title="GitHub Advisory">↗</a></td></tr>
<tr><td nowrap>🟠 8.6</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-145368">CVE-2026-145368</a></td><td>istio.io/istio</td><td>구독하지 않은 자원 오류 응답으로 서버 중단</td><td nowrap><a href="https://github.com/advisories/GHSA-r567-vfff-9c27" title="GitHub Advisory">↗</a></td></tr>
<tr><td nowrap>🟠 8.1</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-137197">CVE-2026-137197</a></td><td>cross-spawn</td><td>배치 파일 실행 인자에 숨긴 명령 실행</td><td nowrap><a href="https://github.com/advisories/GHSA-w3gc-668g-rf8f" title="GitHub Advisory">↗</a></td></tr>
</table>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

- [12월 5일](news/2026-12-05.md): Microsoft Azure API Management (APIM) 등 25건, 그중 Critical 4건과 High 13건
- [12월 4일](news/2026-12-04.md): Acronis Backup 등 22건, 그중 Critical 4건과 High 13건
- [12월 3일](news/2026-12-03.md): Spring 등 39건, 그중 Critical 2건과 High 12건
- [12월 2일](news/2026-12-02.md): HPE 등 52건, 그중 Critical 6건과 High 16건
- [12월 1일](news/2026-12-01.md): TYPO3 CMS 등 24건
<!-- news:end -->

모든 파일은 [news 폴더](news/)에 있습니다.

## 수집 출처

<details>
<summary>수집 출처 5곳 보기</summary>

<!-- sources:start -->
<table>
<tr><th nowrap>출처</th><th nowrap>주소</th><th>지역</th><th>수집 범위</th><th nowrap>오늘</th></tr>
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>boho.or.kr</td><td align="center"><kbd>🇰🇷 한국</kbd></td><td>보안 업데이트 권고</td><td align="center" nowrap><img src="https://img.shields.io/badge/0%EA%B1%B4-6e7681?style=flat-square" alt="0건"></td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>cisa.gov</td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>실제 악용 확인</td><td align="center" nowrap><img src="https://img.shields.io/badge/3%EA%B1%B4-238636?style=flat-square" alt="3건"></td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>cisa.gov</td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap><img src="https://img.shields.io/badge/0%EA%B1%B4-6e7681?style=flat-square" alt="0건"></td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>github.com/advisories</td><td align="center"><kbd>🌐 오픈소스</kbd></td><td>심각도 High 이상</td><td align="center" nowrap><img src="https://img.shields.io/badge/22%EA%B1%B4-238636?style=flat-square" alt="22건"></td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>jvndb.jvn.jp</td><td align="center"><kbd>🇯🇵 일본</kbd></td><td>일본 제품 중심</td><td align="center" nowrap><img src="https://img.shields.io/badge/0%EA%B1%B4-6e7681?style=flat-square" alt="0건"></td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치하기 전에 원문 권고를 확인하세요.
