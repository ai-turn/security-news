<div align="center">

<img src="assets/banner.svg" alt="보안 취약점 소식: 국내외 공개 취약점을 매일 아침 한국어로 정리합니다" width="100%">

<!-- badges:start -->
[![오늘 새 취약점](https://img.shields.io/badge/%EC%98%A4%EB%8A%98%20%EC%83%88%20%EC%B7%A8%EC%95%BD%EC%A0%90-47%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![실제 악용 확인(KEV)](https://img.shields.io/badge/%EC%8B%A4%EC%A0%9C%20%EC%95%85%EC%9A%A9%20%ED%99%95%EC%9D%B8%28KEV%29-0%EA%B1%B4-6e7681?style=flat-square&labelColor=161b22)](news/2026-12-02.md) [![누적](https://img.shields.io/badge/%EB%88%84%EC%A0%81-71%EA%B1%B4-2f81f7?style=flat-square&labelColor=161b22)](news/) [![마지막 갱신](https://img.shields.io/badge/%EB%A7%88%EC%A7%80%EB%A7%89%20%EA%B0%B1%EC%8B%A0-2026--12--02%2016%3A46%20KST-2f81f7?style=flat-square&labelColor=161b22)](https://github.com/ai-turn/security-news/commits/main)
<!-- badges:end -->

</div>

KISA, CISA, GitHub Advisory, JVN에 새로 올라온 취약점을 매일 아침 날짜별 파일 하나로 정리합니다.

## 최근 취약점 목록

실제 악용이 확인된 취약점(CISA KEV)이 먼저 나오고, 나머지는 CVSS 점수가 높은 순서로 나옵니다.

<!-- top:start -->
12월 2일 새 취약점 47건 중 5건 · [전체 목록](news/2026-12-02.md)

<table>
<tr><th nowrap>점수</th><th nowrap>CVE</th><th>대상</th><th width="40%">요약</th><th nowrap>출처</th></tr>
<tr><td nowrap>🔴 9.8</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-89633">CVE-2026-89633</a></td><td>Linux</td><td>커널에서 범위 밖 메모리 읽기와 쓰기</td><td nowrap><a href="https://www.boho.or.kr/kr/bbs/view.do?searchCnd=&amp;bbsId=B0000133&amp;searchWrd=&amp;menuNo=205020&amp;pageIndex=1&amp;categoryCode=&amp;nttId=72338" title="KISA">↗</a></td></tr>
<tr><td nowrap>🔴 9.3</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-128050">CVE-2026-128050</a></td><td>Nextgen Healthcare Mirth Connect</td><td>기본 관리자 계정으로 임의 스크립트 실행</td><td nowrap><a href="https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-01" title="CISA 권고">↗</a></td></tr>
<tr><td nowrap>🔴 9.1</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-140016">CVE-2026-140016</a></td><td>websocket-driver</td><td>구형 웹소켓 메시지로 서버 중단 가능</td><td nowrap><a href="https://github.com/advisories/GHSA-pf93-24xc-xgxc" title="GitHub Advisory">↗</a></td></tr>
<tr><td nowrap>🟠 8.8</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-125130">CVE-2026-125130</a></td><td>OFFIS DCMTK</td><td>읽기 전용 저장소 객체 삭제와 교체 가능</td><td nowrap><a href="https://www.cisa.gov/news-events/ics-medical-advisories/icsma-26-335-02" title="CISA 권고">↗</a></td></tr>
<tr><td nowrap>🟠 8.7</td><td nowrap><a href="https://nvd.nist.gov/vuln/detail/CVE-2026-80466">CVE-2026-80466</a></td><td>WAGO OS Linux</td><td>라우팅 셸 명령 삽입과 장치 설정 변경</td><td nowrap><a href="https://www.cisa.gov/news-events/ics-advisories/icsa-26-335-01" title="CISA 권고">↗</a></td></tr>
</table>
<!-- top:end -->

## 날짜별 목록

<!-- news:start -->
### 2026년 12월

- [12월 2일](news/2026-12-02.md): Linux 등 47건 · 🔴 Critical 4 · 🟠 High 15
- [12월 1일](news/2026-12-01.md): TYPO3 CMS 등 24건
<!-- news:end -->

모든 파일은 [news 폴더](news/)에 있습니다.

## 수집 출처

<!-- sources:start -->
<table>
<tr><th>출처</th><th>지역</th><th>수집 범위</th><th nowrap>오늘</th></tr>
<tr><td><a href="https://www.boho.or.kr/kr/bbs/list.do?menuNo=205020&amp;bbsId=B0000133"><b>KISA 보호나라</b></a><br><sub>boho.or.kr</sub></td><td align="center"><kbd>🇰🇷 한국</kbd></td><td>보안 업데이트 권고</td><td align="center" nowrap><img src="https://img.shields.io/badge/5%EA%B1%B4-238636?style=flat-square" alt="5건"></td></tr>
<tr><td><a href="https://www.cisa.gov/known-exploited-vulnerabilities-catalog"><b>CISA KEV</b></a><br><sub>cisa.gov</sub></td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>실제 악용 확인</td><td align="center" nowrap><img src="https://img.shields.io/badge/0%EA%B1%B4-6e7681?style=flat-square" alt="0건"></td></tr>
<tr><td><a href="https://www.cisa.gov/news-events/cybersecurity-advisories"><b>CISA 보안 권고</b></a><br><sub>cisa.gov</sub></td><td align="center"><kbd>🇺🇸 미국</kbd></td><td>산업제어시스템, 의료기기 포함</td><td align="center" nowrap><img src="https://img.shields.io/badge/3%EA%B1%B4-238636?style=flat-square" alt="3건"></td></tr>
<tr><td><a href="https://github.com/advisories"><b>GitHub Advisory</b></a><br><sub>github.com/advisories</sub></td><td align="center"><kbd>🌐 오픈소스</kbd></td><td>심각도 High 이상</td><td align="center" nowrap><img src="https://img.shields.io/badge/52%EA%B1%B4-238636?style=flat-square" alt="52건"></td></tr>
<tr><td><a href="https://jvndb.jvn.jp/en/"><b>JVN iPedia</b></a><br><sub>jvndb.jvn.jp</sub></td><td align="center"><kbd>🇯🇵 일본</kbd></td><td>일본 제품 중심</td><td align="center" nowrap><img src="https://img.shields.io/badge/1%EA%B1%B4-238636?style=flat-square" alt="1건"></td></tr>
</table>

오늘 칸: 초록은 수집됨, 회색은 새 항목 없음, 빨강은 수집 실패
<!-- sources:end -->

## 메일로 받기

메일 구독은 아직 열지 않았습니다. 구독을 열면 [Buttondown](https://buttondown.com/ai-turn)에서 신청할 수 있습니다.

## 참고

자동으로 수집하고 요약하므로 틀리거나 빠진 내용이 있을 수 있습니다. 조치하기 전에 원문 권고를 확인하세요.
