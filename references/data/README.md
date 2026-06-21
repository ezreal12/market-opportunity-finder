# NAICS 2022 6-digit 산업코드 (벤더링 데이터)

- **파일**: `naics-2022-6digit.csv` — 헤더 `code,title` + 1,012행 (24개 섹터, 6자리 코드)
- **출처**: https://www.census.gov/naics/2022NAICS/6-digit_2022_Codes.xlsx
- **접근 메모**: HTML `/naics/` 경로는 403이나 정적 xlsx는 200으로 받아진다 (curl + 브라우저 UA). 5년 주기로 갱신됨.
- **용도**: 스킬에서 *편향 제거 교차검증*용으로 사용 (오디언스에서 출발한 후보를 NAICS 산업 분류로 역검증).
- **갱신일**: 2026-06-21
