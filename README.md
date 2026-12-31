# 살림의 발견 · 꿀템 모음

유튜브 쇼츠 채널 「살림의 발견」(@일프로꿀템)에 소개된 상품을 **번호·상품명·태그로 검색**할 수 있는 링크 허브입니다.

- 라이브 주소: https://rmffkeldhf22-byte.github.io/salim-links/
- 저장소: https://github.com/rmffkeldhf22-byte/salim-links

## 구성
- `index.html` — 페이지 본체 (모바일 우선, 외부 CDN·폰트 없음, 시스템 다크모드 지원)
- `items.json` — 상품 목록 (페이지가 이 파일을 읽어 카드를 그림)
- `img/NN.jpg` — 썸네일 (360px 폭, JPEG 품질 82)

## items.json 항목 형식
```json
{
  "number": 1,
  "name": "상품명",
  "price": "10,890원",
  "date": "2026-12-30",
  "tags": ["키워드", "..."],
  "image": "img/01.jpg",
  "short_url": "https://youtube.com/shorts/...",
  "url": "https://link.coupang.com/a/...",
  "status": "active"
}
```
- `number` — 쇼츠에서 안내하는 번호(영상과 일치시킬 것). 카드 배지에 표시됨
- `price` / `date` — 영상 제작 시점 기준 가격과 기준일 (사실만)
- `url` — 쿠팡파트너스 제휴 링크. **없으면 빈 문자열 `""`**
- `status` — `"active"`(제휴 링크 있음, `쿠팡에서 보기` 활성) / `"pending"`(제휴 링크 없음, `링크 준비 중` 비활성 표시)

## 새 상품 추가 (매일)
1. `img/NN.jpg` 추가 — 새 편의 `shorts/episodes/YYYY-MM-DD/preview/v2_f1.png`를 360px 폭 JPEG 품질 82로 변환
2. `items.json` 배열에 항목 추가 — 제휴 링크를 아직 못 받았으면 `"url": ""`, `"status": "pending"`으로 두고, 링크를 받으면 `"url"`을 채우고 `"status": "active"`로 바꾼다
3. `main` 브랜치에 push → 1~2분 안에 https://rmffkeldhf22-byte.github.io/salim-links/ 에 반영

주의: 다른 상품의 제휴 링크를 잘못 넣지 말 것. 링크가 없으면 pending으로 유지한다.

## 대가성 문구
쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다. 가격과 순위는 영상 제작 시점 기준이며 구매 전 변동될 수 있습니다. 썸네일은 AI로 생성한 이미지로 실제 상품 사진과 다를 수 있습니다.
