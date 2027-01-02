# 태양타로 루트 홈페이지

`https://a01037780022-sudo.github.io/` 의 루트 안내 페이지입니다.

- **무료 타로 카드 뽑기**: https://a01037780022-sudo.github.io/tarot/ (저장소: `a01037780022-sudo/tarot`)
- **10,000원 심층 자동 리딩 (4개 주제 올인원)**: https://a01037780022-sudo.github.io/tarot/deep.html
- **10분 전화상담 (22,000원) · 20분 집중 상담 (38,000원)**: 카카오톡 채널 '타로 태양골드'로 예약·문의
- **카카오톡 채널 '타로 태양골드'**: https://pf.kakao.com/_zMxcsn
- **네이버 블로그**: https://m.blog.naver.com/msmh6595

## 파일

- `index.html` — 루트 안내 페이지 (단일 파일, CSS 인라인, 외부 의존성 없음)
- `robots.txt` — 검색 로봇 허용 및 사이트맵 위치
- `sitemap.xml` — 루트와 `/tarot/` 주소 등록
- `.nojekyll` — GitHub Pages Jekyll 빌드 생략

## 페이지 구성 메모

- 히어로 버튼 두 개는 '무료 타로 보기 바로가기'(→ `https://a01037780022-sudo.github.io/tarot/#reading` 카드 뽑기 섹션으로 이동)와 '심층 분석 리딩 바로가기'(→ `https://a01037780022-sudo.github.io/tarot/deep.html`)입니다.
- 실제 상담 후기(`#real-reviews`)는 히어로 아래가 아니라 페이지 맨 뒤, `<footer>` 바로 위에 놓습니다. 루트에는 후기 작성 카드(`#reviews`)를 두지 않습니다.
- 모바일(640px 이하)에서는 히어로 버튼 두 개가 한 줄씩 세로로 쌓입니다.

## 검색 등록 메모

- 네이버 서치어드바이저 소유확인 메타태그는 `index.html`의 `<!-- naver-site-verification -->` 주석 자리에 넣습니다.
- 구글 서치 콘솔용 메타태그 자리는 `<!-- google-site-verification -->` 주석입니다.
- 이 페이지에는 meta refresh·자바스크립트 리다이렉트를 넣지 않습니다(네이버 소유확인 거부 사유).
