# g5se-catalog — eBook 카탈로그 (그누보드5 SE 커스터마이징)

그누보드5 SE([gnuboard/g5se](https://github.com/gnuboard/g5se)) 기반으로, 표지 그리드 + **본문 안에서 PDF가 책처럼 펼쳐지는 플립북 뷰어**를 갖춘 eBook 카탈로그 사이트.

원본 참고 사이트: 영남대학교 총동창회 eBook 회보 페이지 (`/bbs/board.php?bo_table=ebook`).

## 추가/변경된 것 (upstream g5se 대비)

| 경로 | 내용 |
|------|------|
| `app/theme/basic/skin/board/catalog/` | **카탈로그 전용 게시판 스킨** (PC) — 갤러리 스킨에서 파생 |
| `app/theme/basic/mobile/skin/board/catalog/` | 모바일 스킨(현재 그리드만, 플립북 미적용) |
| `app/install/ajax.install.check.php` | 설치 시 MySQL 빈 비밀번호 허용 (로컬 XAMPP 편의) |

### 카탈로그 스킨 핵심

- **목록(`list.skin.php`)** — 표지(세로 375×575) + 제목만 보여주는 카드 그리드. 설명/작성자/조회수 제거, 표지 hover 확대.
- **글보기(`view.skin.php`)** — 첨부 중 첫 PDF를 자동 감지해 본문에서 **플립북**으로 펼침.
  - `viewer/pdf.min.mjs`, `viewer/pdf.worker.min.mjs` — [PDF.js](https://github.com/mozilla/pdf.js) (페이지 렌더링)
  - `viewer/page-flip.browser.js` — [StPageFlip](https://github.com/Nodlik/StPageFlip) (페이지 넘김)
  - 표지 클릭 → "전자책 펼쳐보기" → 인라인 책장 넘김, 이전/다음·페이지표시·전체화면 지원.

## 사용법

1. 그누보드5 SE 설치 (PHP 8.x + MySQL/MariaDB). `/install/` 마법사.
2. 관리자 → 게시판 생성: `bo_table=ebook`, PC/모바일 스킨을 **`theme/catalog`**, 갤러리 이미지 375×575, 읽기=전체(1)·쓰기=관리자(10).
3. 글쓰기에서 **표지 이미지 + PDF** 첨부 → 목록 그리드에 표지가 뜨고, 글 안에서 PDF가 플립북으로 펼쳐짐.

> `data/`(업로드 파일·DB 설정)는 `.gitignore`로 제외됩니다. 라이선스는 upstream g5se(GPL)를 따릅니다.
