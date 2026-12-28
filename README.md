# EJU 일본어 PDF 스터디 노트

## GitHub Pages 배포
1. 저장소 `daniehong/EJU-DPF-`의 `main` 브랜치 루트에 `index.html`과 `.nojekyll`을 올립니다.
2. GitHub 저장소의 Settings → Pages로 이동합니다.
3. Build and deployment에서 `Deploy from a branch`를 선택합니다.
4. Branch는 `main`, 폴더는 `/(root)`로 설정하고 Save를 누릅니다.
5. 배포가 완료되면 다음 주소에서 실행됩니다:
   https://daniehong.github.io/PDFreader/

## 참고
- 이 앱은 정적 HTML 앱이라 별도의 서버 코드나 빌드 과정이 필요하지 않습니다.
- PDF.js, Tailwind CSS, Lucide, Google Identity Services를 CDN에서 불러오므로 접속 기기에 인터넷 연결이 필요합니다.
- PDF/주석 등 브라우저 로컬 저장 데이터는 브라우저와 기기별로 분리됩니다.
- Google Drive 연동을 사용하려면 Google Cloud OAuth 설정에서 위 GitHub Pages 주소를 승인된 JavaScript 출처로 등록해야 합니다.
