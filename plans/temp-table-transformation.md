# TEMP TABLE TRANSFORMATION

반복 참조 골격에서 옵티마이저가 G를 한 번 계산해 SYS_TEMP 행 원천에 저장하고 여러 번 재사용할 수 있습니다. 선택되면 아래에 LOAD AS SELECT 및 소비자가 나옵니다.

## SQL 예제

```sql
WITH g AS (SELECT dept_id, SUM(sal) s
FROM plan_emp
GROUP BY dept_id) SELECT /*+ gather_plan_statistics */ a.dept_id, a.s, b.s
FROM g a
JOIN g b ON b.dept_id = a.dept_id;
```

## 행 수와 블록 접근

기초 직원 10,000행 스캔 한 번 250 gets, G 10행을 각각 한 번 읽는 소비자 2개, 최종 10행. 메모리 내 저장이면 TEMP 물리 I/O 0입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
TEMP TABLE TRANSFORMATION
  LOAD AS SELECT (CURSOR DURATION MEMORY) SYS_TEMP...
    HASH GROUP BY             10 rows
      TABLE ACCESS FULL      10000 rows
  HASH JOIN                   10 rows
    VIEW -> TABLE ACCESS FULL SYS_TEMP...
    VIEW -> TABLE ACCESS FULL SYS_TEMP...
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Predicate Information과 Query Block Name을 함께 보고 어떤 조건을 어느 가지에 적용했는지 확인합니다. 가지마다 A-Rows·Starts·Buffers를 기록하며, 재사용 행 원천의 원본 재실행 여부를 대조합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
