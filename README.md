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

### 2026-12-17 지시서 추가 규칙 (매일 새 글에도 똑같이 적용)

- 위치: «사이» 문장을 먼저, 출구 문장을 뒤에 붙입니다. 예) 한국어 «강남역과 신논현역 사이, 강남역 10번 출구에서 도보 약 2~3분». 언어별 문장은 지시서 1-1 표를 그대로 씁니다. 출구 문장만 단독으로 쓰지 않습니다. 헤더 배지·푸터·메타 설명·FAQ 답·JSON-LD 답까지 같은 순서입니다.
  - ko: 강남역과 신논현역 사이 / 강남역 10번 출구에서 도보 약 2~3분
  - en: Between Gangnam Station and Sinnonhyeon Station / About a 2–3 minute walk from Gangnam Station exit 10
  - ja: 江南駅と新論峴駅の間 / 江南駅10番出口から徒歩約2〜3分
  - zh-hans: 位于江南站与新论岘站之间 / 江南站10号出口步行约2~3分钟
  - zh-hant: 位於江南站與新論峴站之間 / 從江南站10號出口步行約2～3分鐘
  - th: ระหว่างสถานี Gangnam และสถานี Sinnonhyeon / เดินจากสถานี Gangnam ทางออก 10 ประมาณ 2~3 นาที
  - vi: Giữa ga Gangnam và ga Sinnonhyeon / Đi bộ khoảng 2~3 phút từ Cửa ra số 10 ga Gangnam
  - id: Di antara Stasiun Gangnam dan Stasiun Sinnonhyeon / Sekitar 2–3 menit berjalan kaki dari Pintu Keluar 10 Stasiun Gangnam
  - ms: Antara Stesen Gangnam dan Stesen Sinnonhyeon / Kira-kira 2~3 minit berjalan kaki dari Pintu Keluar 10 Stesen Gangnam
  - ar: بين محطة غانغنام ومحطة سيننونهيون / على بعد حوالي 2~3 دقائق سيرًا على الأقدام من المخرج 10 لمحطة Gangnam Station
  - mn·ru: 홈페이지 해당 언어판 문장 그대로 (몽골어 «Gangnam өртөө болон Sinnonhyeon өртөөний хооронд», «Gangnam өртөөний 10-р гарцаас гараад алхахад 2-3 минут орчим» / 러시아어 «Между станциями Gangnam и Sinnonhyeon», «Около 2~3 минут пешком от выхода 10 станции Gangnam»)
- 병원 이름: 언어별 정본 하나만 씁니다 — 한국어 에스엠성형외과 / 영어·태국어·인도네시아어 SM Plastic Surgery / 일본어 エスエム（SM）美容整形外科 / 중국어 SM整形外科 / 베트남어 Phòng khám Phẫu thuật thẩm mỹ SM (SM Plastic Surgery) / 말레이어 SM Plastic Surgery (Klinik Pembedahan Plastik) / 아랍어 عيادة SM للجراحة التجميلية. 외국어 글에 한글 괄호를 붙이지 않습니다.
- 원장 이름: 한국어 대표원장 이무영 / 일본어 代表院長 イ・ムヨン(본문 イ・ムヨン院長) / 그 밖의 외국어는 로마자 Lee Muyoung(직함은 지시서 2번 표: 영어 Director Lee Muyoung·Dr. Lee Muyoung, 중국어 간체 代表院长 Lee Muyoung, 중국어 번체 代表院長 Lee Muyoung, 태국어 Dr. Lee Muyoung, 베트남어 Giám đốc y khoa Lee Muyoung, 인도네시아어 Kepala Klinik Lee Muyoung, 말레이어 Pengarah Perubatan Lee Muyoung, 아랍어 مدير العيادة Lee Muyoung, 몽골어 Эмнэлгийн захирал Lee Muyoung, 러시아어 Главный врач Lee Muyoung). 한자 이름·«Lee Moo-young»·현지 문자 표기·«(이무영)»은 쓰지 않습니다.
- JSON-LD: author·publisher 는 병원(기관) 이름으로 둡니다. 원장 개인을 author 로 만들지 않습니다. 실제로 있는 항목(MedicalWebPage 의 name·description, about 의 SurgicalProcedure·howPerformed, FAQPage 의 Question·acceptedAnswer.text, BreadcrumbList)만 화면 글과 같은 문장으로 채웁니다.
- 가슴 검진: «30일차 첫 검진, 이후 1년까지 정기검진»(지시서 1-2 정본). 1년 이후는 «정기적으로 상태 확인», 보형물 파열 여부는 «10년마다 초음파». «3·6·12개월»과 «1주·1개월·2~3회 내원» 같은 숫자 회차는 쓰지 않습니다. 재수술 글은 «내원 일정은 회복 상태에 맞춰 따로 안내».
  - ko: 가슴성형은 수술 후 첫 검진을 30일차에 진행하고, 이후 1년까지 정기검진으로 경과를 확인합니다.
  - en: For breast surgery, the first checkup is conducted on day 30 after surgery, followed by regular checkups through the first year after surgery to monitor progress.
  - ja: 豊胸は手術後、最初の検診を30日目に行い、その後は術後1年まで定期検診で経過を確認します。
  - zh-hans: 隆胸手术后，首次复诊在术后30天进行，此后定期复诊至术后1年，确认恢复情况。
  - zh-hant: 隆乳會在術後第30天進行第一次檢查，之後持續定期檢查至術後1年以確認恢復狀況。
  - th: ศัลยกรรมหน้าอกจะตรวจติดตามผลครั้งแรกในวันที่ 30 หลังผ่าตัด จากนั้นตรวจตามนัดเป็นระยะจนครบ 1 ปีหลังผ่าตัดเพื่อติดตามผล
  - vi: Phẫu thuật ngực thẩm mỹ tiến hành kiểm tra lần đầu vào ngày thứ 30 sau phẫu thuật, sau đó kiểm tra định kỳ đến hết năm đầu tiên sau phẫu thuật để theo dõi diễn tiến.
  - id: Untuk operasi payudara (estetika), pemeriksaan pertama dilakukan pada hari ke-30 setelah operasi, dan selanjutnya perkembangan dipantau melalui pemeriksaan berkala hingga 1 tahun setelah operasi.
  - ms: Bagi Pembedahan Payudara (Estetik), pemeriksaan pertama dilakukan pada hari ke-30 selepas pembedahan, diikuti dengan pemeriksaan berkala sehingga 1 tahun selepas pembedahan untuk memantau perkembangan.
  - ar: في جراحة تجميل الثدي، يُجرى الفحص الأول بعد الجراحة في اليوم 30، ثم فحوص دورية لمتابعة التطورات حتى نهاية السنة الأولى بعد الجراحة.
  - ru: После маммопластики первый контрольный осмотр проводится на 30-й день, далее состояние проверяется на плановых осмотрах в течение первого года после операции.
- 의료 사실: 지시서 4번 «쓸 수 있는 사실»과 sm-ps.co.kr 의 같은 수술·같은 조건 문장에 있는 것만 씁니다. 근거 없는 수치·기간·빈도·회복 단계표·체류 일수·연구 인용·결과 약속(«새 흉터 없음» 등)은 쓰지 않고, 그 문장을 뺍니다.
- 후기 수·리뷰 건수·평점은 쓰지 않습니다.
- 지시서 5번 금지 목록의 표현은 쓰지 않습니다.
- index 글 목록 카드의 소개 문구는 «그 글의 언어»로 씁니다(일본어 글은 일본어, 베트남어 글은 베트남어). 카드에도 위 위치·검진 규칙이 똑같이 적용됩니다.
- 글을 올리기 전에 위 정본·쓸 수 있는 사실·금지 목록과 글을 한 번 대조합니다(화면 글과 JSON-LD 를 각각).

## 의료광고법 준수

- '최고·유일·100% 안전·부작용 없음·무조건' 등 과장·단정 표현 금지.
- 결과·회복은 **개인차**가 있음을 명시하고, **전문의 대면 상담**이 필요하다는 문구를 유지한다.
- 수술 정보는 공식 홈페이지(sm-ps.co.kr) 안내를 기준으로 하고, 확인되지 않은 수치·정책은 단정하지 않는다.
