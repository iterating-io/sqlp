# TABLE ACCESS IN MEMORY FULL

Oracle Database In-Memory 설정, 테이블 지정과 population이 필요합니다. V$IM_SEGMENTS의 실제 적재 상태와 비교합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) inmemory(e) */ SUM(sal)
FROM plan_emp e;
```

## 행 수와 블록 접근

10,000행 → 1행(50,005,000). row-store 기준 250 gets. 블록 대신 5 IMCU에 2,000행씩 있다는 모델은 5 IMCU 입력이며, 실제 열 저장소 읽기와 row-store fallback은 별도로 계측합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

V$IM_SEGMENTS의 POPULATE_STATUS와 BYTES_NOT_POPULATED를 확인합니다. IM 관련 통계는 실행 전후 차이를 보며 row-store 쪽 record와 함께 읽습니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[실행 계획 출력](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Oracle IM 열 저장소](https://docs.oracle.com/en/database/oracle/oracle-database/19/inmem/in-memory-column-store-architecture.html)
