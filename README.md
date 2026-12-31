# 무선 요금제 구간표

KT · SK · LG · SKY 무선 요금제를 월별 · 정책 구간별로 보여주는 조회 페이지입니다.

- **화면**: `index.html` 하나로 되어 있고, `main`에 올리면 GitHub Pages로 자동 배포됩니다.
- **데이터**: Supabase에서 바로 읽습니다. 데이터만 바뀌면 이 저장소는 고칠 필요가 없습니다.
  - `rateplan_sheets`: 월 × 통신사. 기준일 문구(`basis`), 구간 순서(`tiers`), 공개 여부(`published`)
  - `rateplan_plans`: 월별 요금제. 구간(`tier`), KT 스쿨덤·65+·75+덤 구간(`tier_alt`), 월정액(`price`), 선택약정(`contract_price`)

## 새 달 추가

1. `rateplan_sheets`에 새 달을 `published = false`로 넣습니다.
2. `rateplan_plans`에 그 달 요금제를 통째로 넣고 확인합니다.
3. `published = true`로 바꾸면 화면에 나타납니다.

공개 저장소이고 누구나 볼 수 있는 페이지이므로 수수료, 단가, 고객 정보는 넣지 않습니다.
