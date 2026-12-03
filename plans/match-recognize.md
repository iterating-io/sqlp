# MATCH RECOGNIZE 계열

정렬된 입력에서 행 패턴을 찾아 측정식의 값을 내보냅니다. 예제는 증가하는 연속 두 행을 찾고 매치 뒤부터 탐색을 계속합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ first_id, last_id
FROM (SELECT id, sal
FROM plan_emp
WHERE id <= 6) MATCH_RECOGNIZE (ORDER BY id
MEASURES FIRST(a.id) AS first_id, LAST(b.id) AS last_id ONE ROW PER MATCH AFTER MATCH SKIP PAST LAST ROW
PATTERN (a b)
DEFINE b AS b.sal > PREV(b.sal));
```

## 행 수와 블록 접근

입력 6행 → (1,2),(3,4),(5,6)의 3행. PK 2와 heap 1의 3 gets 가정. 실제 정렬/패턴 상태의 메모리와 TEMP는 따로 확인합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Predicate Information과 Query Block Name을 함께 보고 어떤 조건을 어느 가지에 적용했는지 확인합니다. 가지마다 A-Rows·Starts·Buffers를 기록하며, 재사용 행 원천의 원본 재실행 여부를 대조합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Oracle SELECT](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html)
