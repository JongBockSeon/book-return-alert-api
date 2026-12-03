# 발송 내역 API 계약 (SDG-5 / 프런트엔드 SDG-6)

> 초안. 기획 v1 기준 (FC-F020, FC-F014, FC-F012, PR-P020).
> 아래 «미정» 항목은 기획에 정해지지 않아 확정하지 않았습니다.

## `GET /api/send-history`

발송 내역 목록을 **최근 발송 순**으로 반환합니다. 알림은 책마다 따로 나가므로 한 책당 한 줄입니다.

### 응답 200

```json
{
  "items": [
    {
      "id": "string",
      "bookTitle": "string",
      "borrower": "string",
      "sentAt": "2026-12-03T09:00:00+09:00",
      "type": "DAY_BEFORE | DUE_DAY | OVERDUE",
      "result": "SUCCESS | FAILED",
      "failureReason": "RECIPIENT_NOT_FOUND | SEND_FAILED | null",
      "retry": {
        "retried": true,
        "result": "SUCCESS | FAILED | null"
      }
    }
  ]
}
```

| 필드 | 설명 |
|---|---|
| `type` | 하루 전 / 당일 / 연체 |
| `result` | 최종 결과 (재시도 포함) |
| `failureReason` | `result=FAILED`일 때만 값. 수신자 계정을 못 찾음 / 보내다 실패. 표시 문구는 프런트 정의(미정) |
| `retry` | 같은 날짜 안 1회 재시도 여부와 그 결과. 한 알림의 시도는 최대 2번. 계정을 못 찾은 건은 재시도 대상이 아니므로 `retried=false` |

### 오류

- `500` — `{ "message": "string" }` (프런트는 «불러오지 못함» 안내 표시)
- 내역이 없으면 `200` + `"items": []`

## 미정 (기획에 없음)

- 조회 권한 (담당자만 / 사내 전체)
- 기본 조회 기간·페이지 크기 (확정 전까지 페이지네이션 파라미터 없음)
- 실패 사유 표시 문구
