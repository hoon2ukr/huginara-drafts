# huginara-drafts — 후기나라 발행 대기 원고 게시판

네이버 블로그 `후기나라`에 발행하기 전 원고를 모아 두는 GitHub Pages 게시판입니다.
원고 페이지에서 **제목 · 본문(글+사진) · 해시태그**를 복사해 네이버 스마트에디터 ONE에 그대로 붙여넣습니다.

- 게시판: https://hoon2ukr.github.io/huginara-drafts/
- 원고 1: https://hoon2ukr.github.io/huginara-drafts/posts/2026-12-21-botanica/
- 원고 2: https://hoon2ukr.github.io/huginara-drafts/posts/2026-12-21-ai-survival-kit/
- 원고 3: https://hoon2ukr.github.io/huginara-drafts/posts/2026-12-24-ai-checklist/
- 원고 4: https://hoon2ukr.github.io/huginara-drafts/posts/2026-12-26-rama-v/
- 검색엔진 노출 차단: 루트 `robots.txt`(`Disallow: /`) + 모든 HTML `<head>`의 `<meta name="robots" content="noindex, nofollow">`

## 폴더 구조

```
/
├── index.html                 # 게시판 목록 (posts.js를 읽어 카드를 그림)
├── posts.js                   # 원고 목록 데이터 (새 원고는 여기 맨 앞에 추가)
├── robots.txt
└── posts/
    └── 2026-12-21-botanica/   # 원고 하나 = 폴더 하나
        ├── index.html         # 원고 페이지 (상단 도구 영역 + 본문 복사 영역 #article-body)
        └── photo_01~03.jpg    # 본문 사진
```

## 새 원고 추가하기

1. `posts/` 아래에 `YYYY-MM-DD-영문슬러그/` 폴더를 만들고 `index.html`과 사진 파일을 올립니다.
   - 기존 `posts/2026-12-21-botanica/index.html`을 복제해 `<title>`, 도구 영역(제목·카테고리·해시태그·메타 설명), `<article id="article-body">` 내용을 바꾸면 됩니다.
   - 상단 도구 영역에는 `user-select: none`이 적용되어 있어 드래그 복사에 섞이지 않습니다.
   - 본문 `<img>`는 **절대 URL**을 씁니다. 예: `https://hoon2ukr.github.io/huginara-drafts/posts/<폴더>/<파일>.jpg` (스마트에디터에 붙여넣을 때 사진이 따라오게 하려면 절대 URL이어야 합니다.)
   - `<head>`에 `<meta name="robots" content="noindex, nofollow">`를 그대로 둡니다.
2. `posts.js`의 `window.HUGINARA_POSTS` 배열 **맨 앞**에 카드 항목 하나를 추가합니다. (date, title, category, photos, status, summary, href)
3. 커밋·푸시하면 GitHub Pages에 자동 반영됩니다. (1~2분 뒤 확인)

## 발행 방법 (원고 페이지 사용법)

1. 원고 페이지 상단의 **권장 제목**을 복사해 네이버 블로그 제목 칸에 붙여넣기
2. **📋 본문(글+사진) 전체 복사** 버튼을 누르고 스마트에디터 본문에 붙여넣기 (표 4개·사진 3장 포함)
3. **해시태그 10개**를 복사해 태그 칸에 붙여넣기
4. 발행 후 `posts.js`에서 해당 원고의 `status`를 `발행 완료`로 바꾸고 커밋
