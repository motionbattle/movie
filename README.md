# 🍿 우리반 추억 상영회

사진만 올리면 우리 반 1년이 한 편의 영화가 되는 학년말 상영회 웹앱이에요.
설치할 것 없이 브라우저에서 바로 열려요.

## 폴더 구성

| 파일 | 하는 일 |
|---|---|
| `index.html` | 앱 본체 (이 파일 하나에 모든 기능이 들어 있어요) |
| `favicon.ico` · `favicon.svg` | 브라우저 탭 아이콘 |
| `apple-touch-icon.png` | 아이폰·아이패드 홈 화면 아이콘 |
| `icon-192.png` · `icon-512.png` · `icon-maskable.png` | 안드로이드 홈 화면 · 앱 설치 아이콘 |
| `site.webmanifest` | 홈 화면에 추가했을 때 이름 · 색 · 아이콘 설정 |
| `og-image.jpg` | 카카오톡 · 문자 등으로 링크 보낼 때 뜨는 미리보기 그림 |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리게 하는 빈 파일 |

## GitHub Pages로 배포하기

1. 저장소 https://github.com/motionbattle/movie 를 열어요. (Public이어야 무료 Pages가 돼요)
2. 저장소 화면에서 **Add file → Upload files**를 누르고, 이 폴더 안의 파일을 **전부** 끌어다 놓아요.
   - `.nojekyll`은 숨김 파일이라 안 보일 수 있어요. 없어도 동작하지만, 보이면 같이 올려 주세요.
3. **Commit changes**를 눌러 저장해요.
4. 저장소의 **Settings → Pages**에서
   - Source: **Deploy from a branch**
   - Branch: **main**, 폴더 **/ (root)** → **Save**
5. 1~2분 뒤 위쪽에 주소가 떠요: `https://motionbattle.github.io/movie/`

## 주소

- 저장소: https://github.com/motionbattle/movie
- 사이트: **https://motionbattle.github.io/movie/** (Pages 켠 뒤 1~2분 후 열려요)

링크 미리보기 그림 주소도 이 사이트 주소로 이미 넣어 두었어요.
카카오톡에 예전 미리보기가 남아 있다면 [카카오 공유 디버거](https://developers.kakao.com/tool/debugger/sharing)에서 주소를 넣고 **캐시 초기화**를 누르면 새로 떠요.

## 알아두면 좋은 점

- **저장 위치**: 만든 상영회는 서버가 아니라 **그 기기의 그 브라우저 안**에 저장돼요.
  다른 컴퓨터나 다른 브라우저에서 열면 처음부터예요. 재부팅하면 초기화되는 학교 PC나 시크릿 창에서는 내용이 사라질 수 있어요.
- **추천 환경**: 교실 TV·전자칠판에 연결한 PC + 크롬 또는 엣지 최신 버전.
- **휴대폰**: 꼭 이 **링크로** 열어 주세요. html 파일을 카톡이나 파일 앱에서 바로 열면 미리보기로만 열려 버튼이 눌리지 않아요.
  아이폰은 사파리 제한으로 전체 화면이 안 돼서, 가로로 돌려 보면 돼요.
- **마이크(함성 게이지)**: 링크(https)로 열면 상영 시작 때 한 번 허용하면 돼요.
- **인터넷이 끊겨도** 상영은 끝까지 돼요. 다만 일부 글씨체가 기본 글씨체로 바뀌어 보일 수 있어요.
