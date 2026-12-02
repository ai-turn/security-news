<div align="center">

<img src="assets/banner.svg" alt="보안 취약점 소식: 국내외 공개 취약점을 매일 아침 한국어로 정리합니다" width="100%">

<!-- badges:start -->
[![오늘 새 취약점](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%EC%B7%A8%EC%95%BD%EC%A0%90-52%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-0%EA%B1%B4-6e7681?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-76%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--02%2020%3A37%20KST-2f81f7?style=flat-square&labelColor=161b22)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

<a href="https://buttondown.com/ai-turn"><img src="https://img.shields.io/badge/%F0%9F%93%AC%20%EB%A9%94%EC%9D%BC%EB%A1%9C%20%EB%B0%9B%EA%B8%B0-2f81f7?style=for-the-badge" alt="📬 메일로 받기"></a>

<sub>구독 신청은 곧 열립니다.</sub>

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 아침 날짜별 파일 하나로 정리합니다.

## 최근 취약점 목록

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 2일 새 취약점 52건 중 5건 · [전체 목록](news/2026-12-02.md)

<table>
<tr><th nowrap>점수</th><th nowrap>CVE</th><th>대상</th><th width="40%">요약</th><th nowrap>출처</th></tr>
<tr><td nowrap>🔴 10.0</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-137285">CVE-2026-137285</a></td><td>HPE</td><td>고정 인증 정보와 명령 주입 취약점 발견</td><td nowrap><a href="https://www.boho.or.kr/kr/bbs/view.do?searchCnd=&amp;bbsId=B0000133&amp;searchWrd=&amp;menuNo=205020&amp;pageIndex=1&amp;categoryCode=&amp;nttId=72339" title="KISA">↗</a></td></tr>
<tr><td nowrap>🔴 9.8</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-89633">CVE-2026-89633</a></td><td>Linux</td><td>커널 메모리 범위 밖 읽기 취약점 발견</td><td nowrap><a href="https://www.boho.or.kr/kr/bbs/view.do?searchCnd=&amp;bbsId=B0000133&amp;searchWrd=&amp;menuNo=205020&amp;pageIndex=1&amp;categoryCode=&amp;nttId=72338" title="KISA">↗</a></td></tr>
<tr><td nowrap>🔴 9.8</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-136666">CVE-2026-136666</a></td><td>WTW-NEKO uses hard-coded credentials</td><td>카메라에 고정된 인증 정보 포함</td><td nowrap><a href="https://jvndb.jvn.jp/en/contents/2026/JVNDB-2026-000187.html" title="JVN">↗</a></td></tr>
<tr><td nowrap>🔴 9.3</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-128050">CVE-2026-128050</a></td><td>Nextgen Healthcare Mirth Connect</td><td>기본 관리자 암호로 임의 스크립트 실행</td><td nowrap><a href="https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01" title="CISA 권고">↗</a></td></tr>
<tr><td nowrap>🔴 9.1</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-140016">CVE-2026-140016</a></td><td>websocket-driver</td><td>짧은 메시지로 중복 발생 또는 서버 중단</td><td nowrap><a href="https://github.com/advisories/GHSA-pf93-24xc-xgxc" title="GitHub Advisory">↗</a></td></tr>
</table>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

- [12월 2일](news/2026-12-02.md): HPE 등 52건 · 🔴 Critical 6 · 🟠 High 16
- [12월 1일](news/2026-12-01.md): TYPO3 CMS 등 24건
<!-- news:end -->

모든 파일은 [news 폴더](news/)에 있습니다.

<details>
<summary><h2>수집 출처</h2></summary>

<!-- sources:start -->
<table>
<tr><th nowrap>출처</th><th nowrap>주소</th><th>지역</th><th>수집 범위</th><th nowrap>오늘</th></tr>
<tr><td nowrap><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a></td><td nowrap>boho.or.kr</td><td align="center"><kbd>🇰🇷 한국</kbd></td><td>보안 업데이트 권고</td><td align="center" nowrap><img src="https://img.shields.io/badge/7%EA%B1%B4-238636?style=flat-square" alt="7건"></td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a></td><td nowrap>cisa.gov</td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>실제 악용 확인</td><td align="center" nowrap><img src="https://img.shields.io/badge/0%EA%B1%B4-6e7681?style=flat-square" alt="0건"></td></tr>
<tr><td nowrap><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a></td><td nowrap>cisa.gov</td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap><img src="https://img.shields.io/badge/3%EA%B1%B4-238636?style=flat-square" alt="3건"></td></tr>
<tr><td nowrap><a href="https://github.com/advisories"><b>GitHub Advisory</b></a></td><td nowrap>github.com/advisories</td><td align="center"><kbd>🌐 오픈소스</kbd></td><td>심각도 High 이상</td><td align="center" nowrap><img src="https://img.shields.io/badge/52%EA%B1%B4-238636?style=flat-square" alt="52건"></td></tr>
<tr><td nowrap><a href="https://jvndb.jvn.jp/index.html"><b>JVN iPedia</b></a></td><td nowrap>jvndb.jvn.jp</td><td align="center"><kbd>🇯🇵 일본</kbd></td><td>일본 제품 중심</td><td align="center" nowrap><img src="https://img.shields.io/badge/4%EA%B1%B4-238636?style=flat-square" alt="4건"></td></tr>
</table>
<!-- sources:end -->

</details>

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치하기 전에 원문 권고를 확인하세요.
