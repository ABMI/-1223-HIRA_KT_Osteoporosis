# HIRA10DENOvsBP — 2026-12-23
심평원 제출용

- 최신 HIRA10 원본에서 HIRA9 대비 #3-3 면역억제제 inclusion rule만 삭제된 것을 양 군 JSON 비교로 확인. 실행 SQL에서도 면역억제제 확인 및 조회 제거. 잔여 미사용 concept set도 제거.
- KT status 42539502 1회 이상, 최초 관찰 status가 index 180일 이전/당일이며 index 이전 procedure가 없는 경우 인정. Procedure 우선, 최근 procedure 179일 제외, 이전 치료 제한과 나머지 적격조건 유지. 최초 실제 수술일은 아님.
- HIRA9 연구용 SQL 보정(약제 source, 골다공증·골절 추가 ID, 부위별 180일 clean, shared fracture, ESRD 중복 제거) 유지.
- 최신 HIRA10 cmAnalysisList.json 그대로: 1:1 PSM, 0.2 standardized logit, CV=true, errorOnHighCorrelation=true, 30개 공변량 옵션. 아주대에서 소표본 검증용으로 변경할 경우 별도 사본에서만 변경.
- renv.lock은 아주대 실제 snapshot 그대로, R4.1.0, CohortMethod4.2.2; 86개 패키지. R/JDBC/Oracle 호환성 별도 확인. .Rprofile 자동 bootstrap 비활성화; 필요시 승인 환경에서 renv restore. 
- VerifyDependencies 수정 유지, KM 빈 파일 및 balance 빈 파일/빈 행 예외 처리. 다른 분석 오류는 숨기지 않음.
- 실제 기준별 ATLAS inclusion attrition 집계는 최적화 SQL에 없으므로 별도 집계 필요. CM attrition과 혼동 금지.
- 실제 HIRA10 R/DB 실행은 아직 미검증. 합성 SQL 테스트는 통과. 이전 HIRA9 SQL Server 코호트 생성, AJOU8의 수정 PS/반출 검증과 구분.
- DB 접속 정보는 사이트에서 직접 입력. 별도 전용 테이블/결과 폴더 사용. 반출은 기관 규정 준수.
