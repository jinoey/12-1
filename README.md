# SIMILE LAND

인디밴드 심아일랜드(SIMILE LAND)를 소개하는 3D 인터랙션 웹사이트입니다.
UX미디어디자인 기말 프로젝트 · 정지연

## 구성
- `index.html` — 사이트 전체 (Three.js r128, CDN에서 불러옴)
- `intro/` — 첫 화면 "we wanna make you smile" 단어 이미지
- `snd/` — 배경음악, 아이들 소리, 인트로 목소리
- `btn/` — 메뉴 버튼 이미지
- `covers/` — 앨범 커버
- `tex/` — 잔디, 벽돌, 기와, 흙, 나뭇잎, 로고 재질
- `mv/` — TV에 나올 뮤직비디오 미리보기 클립 (선택)

## 실행
파일을 더블클릭해서 열면 브라우저 보안 때문에 이미지와 소리가 안 나올 수 있습니다. 로컬 서버로 여세요.

```
cd simile-land
python3 -m http.server 8000
```
브라우저에서 http://localhost:8000 접속

## GitHub Pages로 배포
1. 이 폴더 안의 파일 전체를 저장소 루트에 올립니다 (`index.html`이 맨 위에 있어야 함).
2. 저장소 Settings → Pages → Branch를 `main` / `/(root)`로 선택하고 Save.
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/` 주소로 열립니다.

## 전시용 팁
크롬을 `--autoplay-policy=no-user-gesture-required` 옵션으로 실행하면 첫 클릭 없이 인트로 소리가 바로 재생됩니다.
