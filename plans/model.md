# SQL MODEL 계열

차원 값으로 셀을 주소 지정하고 규칙을 적용합니다. 계획에서 SQL MODEL ORDERED/자동 순서 처리 표시를 확인할 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ id, s
FROM (SELECT id, sal s
FROM plan_emp
WHERE id <= 5) MODEL DIMENSION BY (id)
MEASURES (s) RULES UPDATE (s[1] = s[2] + 10);
```

## 행 수와 블록 접근

입력 5행에 셀 1개를 갱신해 s[1]=12, 출력 5행. PK 2와 heap 1로 3 gets 모델이며 메모리 상태를 바꿉니다.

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

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Oracle SQL MODEL](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/sql-modeling-data-warehouses.html)
