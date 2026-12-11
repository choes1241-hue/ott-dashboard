OTT 구독·시청 대시보드 웹앱
================================

구성 파일
- index.html : 대시보드 화면 및 필터/차트 기능
- data.json : 업로드한 시험 데이터.xlsx의 420개 행을 웹용으로 변환한 데이터

배포 방법 (Vercel)
1. https://vercel.com 에 접속해 계정을 만들거나 로그인합니다.
2. 이 ZIP을 압축 해제합니다.
3. Vercel 대시보드에서 Add New -> Project -> Deploy a static site (또는 프로젝트 가져오기)를 선택합니다.
   GitHub를 요구하면 GitHub에 이 폴더를 업로드한 뒤 해당 저장소를 Import합니다.
4. Framework Preset은 Other, Build Command는 비워두고, Output Directory는 ./ 로 설정합니다.
5. Deploy를 누르면 https://프로젝트이름.vercel.app 주소가 생성됩니다.

로컬 미리보기
- index.html을 브라우저에서 직접 열어도 동작할 수 있지만, data.json fetch 때문에 로컬 서버를 권장합니다.
- VS Code의 Live Server 확장으로 index.html을 열면 됩니다.

주의
- 차트 라이브러리 Chart.js를 CDN에서 불러오므로 배포/실행 시 인터넷 연결이 필요합니다.
- KPI는 고유 회원 ID가 아니라 결제번호 기준 구독 건수이며, 데이터에 실제 이탈률 필드가 없어 이탈률을 표시하지 않습니다.
