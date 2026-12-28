# 리젠트마린 수송팀 배차 현황판 (HOTEL REGENTMARINE THE BLUE)

호텔 리젠트마린 더 블루 수송팀의 **호텔출발 · 공항픽업 배차표**를 보여 주는 무료 웹 현황판입니다.

- **웹 주소 (GitHub Pages)**: https://pongpal588-ui.github.io/regent-fids/
- **배차 데이터**: [`dispatch.json`](dispatch.json) — 편명 · 시각 · 출발/픽업 구분 · 담당 기사 이름 · 인원 · 비고만 담습니다.
- **60초 자동 동기화**: 화면을 열어 두면 60초마다 `dispatch.json`을 다시 읽어 최신 배차표로 갱신합니다.
  오른쪽 위에 `동기화 HH:MM`이 초록색으로 표시되면 최신 배차표를 받은 상태입니다.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 화면(V7). GitHub Pages에서 그대로 열립니다. |
| `dispatch.json` | 그날의 배차표. 배차가 바뀌면 이 파일만 수정하면 1분 안에 모든 화면에 반영됩니다. |
| `status.json` | (선택) 실시간 운항 상태. 없어도 페이지는 정상 동작하며, 나중에 올라오면 자동으로 읽어 표시합니다. |

## dispatch.json 형식

```json
{
  "version": 7,
  "updatedAt": "2026-12-28T14:58:19+09:00",
  "DISPATCH_DAY": "20261228",
  "DISPATCH_LABEL": "26.12.28",
  "ROUTE_FLIGHT_MIN": { "김포": 55, "부산": 40 },
  "DRV_COLOR": { "김정길": ["#7030A0", "#FFFFFF"] },
  "ITEMS": [
    { "id": "1", "time": "05:05", "kind": "send", "flight": "LJ7492", "pax": 10, "driver": "yn", "name": "김윤희", "note": "" }
  ]
}
```

- `kind`: `"send"`(호텔출발) / `"pickup"`(공항픽업)
- `DISPATCH_DAY`: 배차 날짜 8자리(`YYYYMMDD`)

## 안내

- 이 저장소에는 **API 키 · 이메일 · 전화번호 · 주소 · 재산/소송 등 개인정보가 전혀 없습니다.**
- 공개되는 것은 배차표 숫자(편명, 시각, 출발/픽업, 담당 기사 이름, 인원, 비고)와 화면(HTML/CSS/JS)뿐입니다.
- 실시간 이착륙·FR24 위치 연동은 PC용 프로그램(로컬 서버)에서만 동작하며, 이 저장소에는 포함되지 않습니다.
