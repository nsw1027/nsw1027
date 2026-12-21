<!-- 상단 배너 (움직이는 SVG) -->
<img src="https://raw.githubusercontent.com/nsw1027/nsw1027/main/banner.svg?v=3" width="100%" alt="Nam SangWoo · Backend Developer"/>
<div align="center">
<a href="mailto:wldn1284@naver.com"><img src="https://img.shields.io/badge/Email-wldn1284%40naver.com-1E2A5A?style=for-the-badge&logo=naver&logoColor=white"/></a>
<a href="https://velog.io/@sangwoo_dev_log"><img src="https://img.shields.io/badge/Blog-velog-3B5BDB?style=for-the-badge&logo=velog&logoColor=white"/></a>
<a href="https://cammarket.up.railway.app"><img src="https://img.shields.io/badge/Live-Campus%20re%3AMarket-5C7CFA?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
<br><br>
"다른 학교에 같은 학번이 있으면?"
기능을 만든 다음, 이상한 경우부터 넣어 보는 백엔드 개발자 남상우입니다.
<sub>선반 가공 → 디자인·영상 → 시스템 모니터링을 거쳐, 지금은 Java · Spring Boot 백엔드를 공부하고 있습니다.</sub>
</div>
<br>
<table>
<tr>
<td align="center" width="33%">
🔐
로그인·보안 담당
<sub>회원가입·로그인·권한을 맡아<br>4명의 기능을 하나의 로그인으로 연결</sub>
</td>
<td align="center" width="33%">
🧪
"이런 경우엔?" 먼저 테스트
<sub>같은 학번 충돌, 동시 등록 초과를<br>직접 테스트로 찾아 고침</sub>
</td>
<td align="center" width="33%">
📺
시스템 모니터링 1년
<sub>교대 근무로 송출 시스템을 지켜보며<br>문제가 생기면 바로 확인하고 보고</sub>
</td>
</tr>
</table>
<br>
📂 Projects
<table>
<tr>
<td width="50%" valign="top">
<a href="https://cammarket.up.railway.app"><img src="https://raw.githubusercontent.com/nsw1027/Campus-Remarket/main/01_main.jpg" width="100%"/></a>
🎓 Campus re:Market
<sub>팀 프로젝트 · 4명</sub>
같은 학교 학생끼리 공강 시간에 바로 전공책을 거래하는 서비스
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/> <img src="https://img.shields.io/badge/MyBatis-B22222?style=flat-square&logoColor=white"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
내 담당 · 회원·로그인·보안 · 팀원 기능 통합
<a href="https://cammarket.up.railway.app"><img src="https://img.shields.io/badge/Live%20Demo-1E2A5A?style=for-the-badge"/></a>
<a href="https://github.com/nsw1027/Campus-Remarket#readme"><img src="https://img.shields.io/badge/README-3B5BDB?style=for-the-badge&logo=github&logoColor=white"/></a>
</td>
<td width="50%" valign="top">
<a href="https://hidden-gem.buzzytune8193.chatgpt.site/"><img src="https://raw.githubusercontent.com/nsw1027/hidden-gem/main/01_main_1.jpg" width="100%"/></a>
💎 숨은 보석
<sub>팀 프로젝트</sub>
이웃이 추천하는 동네 가게와 입구 접근성 정보를 함께 보는 서비스
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
내 담당 · 배리어프리 '가는 길' · 현장 기록·이웃 재확인
<a href="https://hidden-gem.buzzytune8193.chatgpt.site/"><img src="https://img.shields.io/badge/Live%20Demo-1E2A5A?style=for-the-badge"/></a>
<a href="https://github.com/nsw1027/hidden-gem#readme"><img src="https://img.shields.io/badge/README-3B5BDB?style=for-the-badge&logo=github&logoColor=white"/></a>
</td>
</tr>
</table>
✨ Campus re:Market 핵심 성과
	내용
🏫 학교 격리	다른 학교 같은 학번이 섞이는 문제 발견 → `학교번호:학번` 고유 키 + UNIQUE로 해결
⚡ 동시성	매니저 등록이 동시에 들어오면 3명 제한 초과 → `SELECT … FOR UPDATE` + `@Transactional`
🔐 세션 보안	비밀번호를 바꿔도 다른 기기 로그인 유지 → `credentials_version`으로 예전 세션 무효화
🤝 통합	로그인 통합 후 리뷰 기능 오류 → 팀원 코드 수정 없이 세션 값 추가 + 로그인 정보 API
<details>
<summary><b>🔧 숨은 보석에서 해결한 문제 펼쳐 보기</b></summary>
<br>
	내용
🔁 중복 확인 방지	같은 사람이 한 제보를 여러 번 "확인" → 제보 번호 + 기기를 기본키로, 본인 제보 확인은 막음
📅 정보 신선도	언제 확인한 정보인지 모름 → 현장 확인일 저장, 90일 지나면 "재확인 권장"
❌ 모순 제보	입구 '경사로 있음' + 시설 '경사로 없음' 같은 제보 → 저장 전 항목끼리 비교해 거절
</details>
<br>
📝 jobproof <sub>개인 프로젝트 · 진행 중</sub> — 이력서 정보를 한곳에 관리하고, 채용공고와 비교해 부족한 기술을 알려 주는 서비스 · 저장소 보기
<br>
🛠 Tech Stack
<div align="center">
<img src="https://skillicons.dev/icons?i=java,spring,mysql,react,js,nodejs&theme=dark" />
<br>
<img src="https://skillicons.dev/icons?i=html,css,git,github,idea,vscode&theme=dark" />
<sub>Java · Spring Boot · MyBatis · JPA · MySQL · React · Node.js · Git</sub>
</div>
<br>
🧭 Journey
<div align="center">
⚙️ 선반 가공  →  🎨 디자인·영상  →  📺 시스템 모니터링  →  💻 백엔드 개발
</div>
<details>
<summary><b>자세히 보기</b></summary>
<br>
시기	내용
2017	인천기계공업고등학교 메카트로닉스과 · 선반 가공 현장 근무
2023	UI/UX 웹퍼블리셔, 일러스트·포토샵 과정 수료 · GTQ 1급
2024	마케팅 인턴, 영상 제작·SNS 마케팅
2025 – 2026	송출 시스템 모니터링 1년 (교대 근무)
2026.07 – 2027.02	AI활용 풀스택 부트캠프 · 팀 프로젝트 2개 배포
</details>
<details>
<summary><b>📚 공부하면서 고민한 것들</b></summary>
<br>
주제	정리한 내용
동시성	동시에 들어온 요청은 코드 순서대로 처리되지 않는다 → 잠금과 트랜잭션으로 순서를 만든다
세션 관리	비밀번호를 바꿔도 세션은 저절로 끊기지 않는다 → 버전 번호로 무효화
JPA N+1	FetchType만 바꾼다고 해결되지 않는다 → Fetch Join, `@EntityGraph`, batch size
Spring Security	BCrypt 암호화, 폼 로그인, 역할별 접근 제한
</details>
<details>
<summary><b>📈 GitHub Activity 펼쳐 보기</b> <sub>실제 커밋 기록으로 매일 자동 업데이트</sub></summary>
<br>
<img src="https://raw.githubusercontent.com/nsw1027/nsw1027/main/profile-3d-contrib/profile-night-view.svg" width="100%" alt="실제 GitHub 커밋 기록 3D 그래프"/>
</details>
<br>
<div align="center">
<img src="https://img.shields.io/badge/GTQ%201급-취득-5C7CFA?style=flat-square"/>
<img src="https://img.shields.io/badge/컴퓨터응용선반기능사-취득-5C7CFA?style=flat-square"/>
<img src="https://img.shields.io/badge/정보처리기능사-2027%20응시%20예정-1E2A5A?style=flat-square"/>
<br><br>
읽어 주셔서 감사합니다 🙌
</div>
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F1630,50:1E2A5A,100:3B5BDB&height=6&section=footer" width="100%"/>
