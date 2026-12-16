# STRUCTURE — anoos-sample (아누스 anoos)

> 배포 주소(예정): https://anoos-sample.lgt3232.workers.dev/ · 레포 Daorl8/anoos-sample(**비공개 · 이름 그대로**) · v0.1.0 「Monochrome Gift Edit」

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인 · 제비 로고 벡터 symbol) | ✅ |
| an-hero.webp | 히어로 1100×1375(식용꽃 고운단자) | ✅ |
| an-berry.webp · an-pastel.webp · an-yakgwa.webp · an-grape.webp · an-white.webp | 답례품 사진 5장 800×800 | ✅ |
| an-bojagi.webp | 예약 사진 900×1125(보자기) | ✅ |
| an-pretendard.woff2 | Pretendard 300–700 서브셋 | ✅ |
| an-outfit.woff2 | Outfit 300–600 ASCII · © | ✅ |
| og-an.jpg | 공유 이미지 1200×630(anoos + 제비 | 사진) | ✅ |
| favicon-an.png | 아이콘 180×180(흰 + 제비) | ✅ |
| wrangler.toml | name = anoos-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md(사진 출처 포함) (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 흰 · 제비 + anoos + 아누스 · 메뉴 4 · 카카오톡 예약 / 900 미만 헤더 버튼 숨김 + 섹션 링크 줄) → 히어로 #top(PC 7:5 = 글[서울 강동 | 떡 답례품 · 큰 anoos + 제비 · Korean sweets, reimagined · 소개 · 100% 예약제 입니다. · 버튼 3] | 사진) → #gift(흰 · 제목 | 문장 · 사진 큰 1 + 4) → #use(먹 띠 · 옅은 큰 제비 · 용도 4줄 · 추천 문장) → #reserve(흰 · 보자기 사진 | 100% 예약제 · 문장 3 · 카카오 · 전화) → #visit(회색 · 주소 · 지하철 · 영업시간 + 예약 안내 줄 · 전화 · 버튼 | 지도) → 푸터(먹) → 모바일 하단 바(카카오톡 예약 · 전화 · 오시는 길)

## 토큰
흰 #FFFFFF · 회색 면 #F3F3F3 · 선 #E3E3E3 · #CFCFCF · 먹 #111111 · 본문 #3A3A3A · 회색 글자 #5F5F5F · 먹 위 글자 #B5B5B5 · 모서리 2px · --head PC 73 / 모바일 103 / 가로 폰 61

## 로고 다시 만들기
img 715×715 제비 원본(_원문.md 사진 출처) · 2배 확대 · 밝기 < 110 · potrace 반전 마스크 · 영역 x 85–639 · y 193–588.
