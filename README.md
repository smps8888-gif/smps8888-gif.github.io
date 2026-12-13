# 에스엠성형외과 · 다국어 의학 FAQ (GitHub Pages)

서울 서초구 강남대로 435 주류성빌딩 9층, 에스엠성형외과(SM Plastic Surgery, 대표원장 이무영·성형외과 전문의)의
AEO(Answer Engine Optimization)용 정적 사이트입니다. 공식 홈페이지는 https://sm-ps.co.kr/ 입니다.

- 공개 주소: https://smps8888-gif.github.io/
- 배포: `main` 브랜치 루트, GitHub Pages(Deploy from a branch)
- 매일 3편(영문 1 + 일문 1 + 국문/다국어 1)을 추가하는 scheduled action과 함께 운영됩니다.

## 폴더 구조

```
index.html                  병원 소개 · 진료 분야 · FAQ 글 목록 · 오시는 길 (MedicalClinic + FAQPage JSON-LD)
robots.txt                  Allow: / + Sitemap
sitemap.xml                 index + 모든 글 URL
assets/style.css            공용 스타일시트 (새 글도 이 파일만 링크)
ko/  en/  ja/  (th/ mn/ vi/ id/ ar/ ...)   언어별 글
```

글 파일명 규칙: `{언어}/{주제-슬러그}.html` — 소문자·하이픈, 예: `en/rhinoplasty-revision-cartilage-guide.html`

## 새 글 작성 규칙

1. `assets/style.css`를 `<link rel="stylesheet" href="/assets/style.css">`로 링크한다(절대경로, 하위 폴더에서도 동작).
2. `<head>`에 `title`, `meta name="description"`, `link rel="canonical"`, OG 태그(`og:type=article`)를 넣는다.
3. 본문 구조: **핵심 요약(.summary) → 목차(.toc) → 질문형 `<h2>` 소제목 → 비교 표(.table-wrap) → FAQ(.faq details) → 병원 안내(.clinic-box) → 면책(.disclaimer)**.
4. JSON-LD `@graph`: `MedicalWebPage`(datePublished/dateModified, about=SurgicalProcedure, author=Organization) + `FAQPage` + `BreadcrumbList`. 본문 FAQ 문구와 JSON-LD 답변을 동일하게 유지한다.
5. 상단 헤더·푸터는 기존 글에서 복사하되 링크는 `/#...`(홈 섹션)으로 건다. 언어 코드는 `<html lang="ko|en|ja|th|mn|vi|id|ar|ms|zh|ru">`. 아랍어처럼 오른쪽에서 왼쪽으로 읽는 언어는 `<html lang="ar" dir="rtl">`로 쓰면 `assets/style.css`의 `html[dir="rtl"]` 규칙이 표·목록·FAQ 아이콘의 좌우를 맞춘다(전화번호는 자동으로 LTR 처리).
6. 발행 후 `index.html`의 `#articles` 목록(맨 위가 최신)과 `sitemap.xml`에 URL을 추가한다.

## 의료광고법 준수

- '최고·유일·100% 안전·부작용 없음·무조건' 등 과장·단정 표현 금지.
- 결과·회복은 **개인차**가 있음을 명시하고, **전문의 대면 상담**이 필요하다는 문구를 유지한다.
- 수술 정보는 공식 홈페이지(sm-ps.co.kr) 안내를 기준으로 하고, 확인되지 않은 수치·정책은 단정하지 않는다.
