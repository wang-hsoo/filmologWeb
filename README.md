# FILMOLOG Site

앱(`filmolog`)과 별도의 정적 웹사이트입니다. AdMob `app-ads.txt` 및 Play 스토어용 페이지 호스팅용.

## 파일

| 파일 | 용도 |
|------|------|
| `app-ads.txt` | AdMob 게시자 인증 (`pub-4376785638228449`) |
| `index.html` | 개발자 웹사이트 랜딩 |
| `privacy.html` | 개인정보처리방침 |

## GitHub Pages 배포 (권장)

1. GitHub에 새 저장소 생성 (예: `filmolog-site`)
2. 이 폴더 내용을 push
3. 저장소 **Settings → Pages → Source: Deploy from branch → `main` / root**
4. 배포 URL 확인:
   - 사용자 페이지 `username.github.io` 저장소 → `https://username.github.io/app-ads.txt`
   - 프로젝트 페이지 → `https://username.github.io/filmolog-site/app-ads.txt`

## Play Console / AdMob 설정

1. **Play Console** → 스토어 등록정보 → **개발자 웹사이트**에 Pages URL 입력  
   (예: `https://username.github.io/filmolog-site`)
2. 브라우저에서 `…/app-ads.txt` 직접 열어 한 줄이 보이는지 확인
3. **AdMob** → 앱 → app-ads.txt 상태가 승인될 때까지 대기 (수 시간~수일)

## 앱 연동 (선택)

개인정보처리방침을 이 사이트로 바꾸려면 `filmolog` 앱의  
`src/lib/links/legalLinks.ts` 의 `PRIVACY_POLICY_URL` 을 배포 URL + `/privacy.html` 로 변경하세요.

현재 앱은 Notion URL을 사용 중입니다.
