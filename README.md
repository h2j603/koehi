# koehi

hyuk.xyz의 이전(舊) 웹. 원래 `h2j603/h2j603.github.io` 저장소의 `old/`
폴더에 보존돼 있던 정적 사이트를 이 저장소로 이전한 것이다. 이름은 이 웹이
영향을 받은 Kohei Sugiura(杉浦康平)의 『印刷ユーザーガイド』에서 따왔다.

## 구성

- **정적 사이트** — 빌드 단계 없음. HTML/CSS/JS를 그대로 서빙한다.
- **백엔드: Supabase** — 작품(`works`)과 항목(`bullets`)을 런타임에 불러온다.
  설정이 없거나 fetch가 실패하면 `index.html`의 정적 fallback 마크업이 남는다.

| 파일 | 역할 |
|---|---|
| `index.html` | 메인 페이지 (A4 2×2 그리드 + 명함 page2) |
| `admin.html` / `admin.css` / `js/admin.js` | 관리자 패널 (Supabase 로그인 + CRUD) |
| `under-construction.html` | 공사 중 안내 페이지 |
| `style.css` / `script.js` | 메인 스타일 + 셀 배치/색 랜덤화 |
| `js/config.js` | Supabase URL + anon key |
| `js/supabase-client.js` | Supabase 클라이언트 초기화 |
| `js/render.js` | 공개 페이지 렌더러 (works/bullets fetch) |
| `supabase/schema.sql` | DB 스키마 (테이블·RLS·스토리지·시드) — 1회용 |

## 배포

`.github/workflows/deploy.yml`이 저장소 루트를 GitHub Pages 아티팩트로
업로드해 배포한다 (push 또는 수동 dispatch). Pages source는 워크플로가
`actions/configure-pages`로 자동 활성화한다. 게시 주소는
`https://h2j603.github.io/koehi/`.
