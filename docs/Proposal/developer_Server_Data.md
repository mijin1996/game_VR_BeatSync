# 서버 · 데이터 연동 — VR BeatSync



`D08-SERVER` · v1.1 · `Draft` · 서버 개발자

## 1. 목적
데이터 저장 위치와 서버 검증 범위를 정의합니다.

## 2. 지금 저장하는 것 (코드 기준)
**아무것도 저장하지 않습니다.** 곡 · 난이도 데이터는 ScriptableObject(`SongsData` · `DifficultyData`)와 비트맵 JSON으로 빌드에 들어 있습니다.

## 3. 저장 위치 (제안)
| 데이터 | 저장 위치 | 이유 |
|---|---|---|
| 곡별 · 난이도별 최고 점수 · 랭크 | 기기 | 개인 기록(타 사용자 비공개) |
| 해금 상태 (다음 난이도) | 기기 | |
| 박자 보정값 (`_timingOffset`) | 기기 | 기기마다 다름 |
| 플레이 설정 (앉아서 모드 · 키 높이 · 칼 길이) | 기기 | |
| 곡 팩 구매 | 스토어 구매 기록 | 재설치 시 복원 |
| 랭킹 (보류) | 서버 또는 스토어 리더보드 | 위조 방지 |

**저장 형식 (제안)** — 데이터 원본 JSON 규칙과 맞춤.
```json
{
  "version": 1,
  "timing_offset_ms": -35,
  "seated_mode": false,
  "records": [
    { "song_id": "SONG_001", "difficulty": "Hard", "best_score": 1820, "best_rank": "A", "cleared": true }
  ]
}
```
> `Application.persistentDataPath`에 파일 하나로 저장합니다. 키가 여러 개인 `PlayerPrefs`보다 곡이 늘어날 때 관리가 쉬움. 불러오기 실패 시 기본값으로 시작하고 원본은 `.bak`으로 남김.

## 4. 곡 데이터 연동
| 항목 | 내용 |
|---|---|
| 지금 | Beat Sage가 만든 `.dat`를 `.json`으로 이름만 바꿔 사용 (`Sounds/BeatSaga/`) |
| 곡 ID | `SONG_001`처럼 ID를 정하고 폴더 · ScriptableObject · 기록에서 같은 ID 사용 → [F-05](common_needFix.md#8-정할-것) |
| 곡 팩 | 빌드에 넣는 방식(업데이트) vs 내려받는 방식(Addressables) 결정 |
