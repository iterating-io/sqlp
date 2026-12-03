# LOAD AS SELECT (CURSOR DURATION MEMORY)

선택된 물질화 계획에서 집계 10행을 커서 수명에 맞춰 저장합니다. 이 옵션이 보여도 여유 메모리와 실행 환경에 따라 TEMP를 쓸 수 있습니다.

## SQL 예제

```sql
WITH g AS (SELECT dept_id, SUM(sal) s
FROM plan_emp
GROUP BY dept_id) SELECT /*+ gather_plan_statistics */ a.dept_id, a.s, b.s
FROM g a
JOIN g b ON b.dept_id = a.dept_id;
```

## 행 수와 블록 접근

원본 스캔 250 gets. 32B×10 = 320B의 단순 투영 데이터이며 엔진 오버헤드는 별도입니다. 8 KiB TEMP 1블록을 쓰고 두 소비자가 각각 다시 물리 읽었다는 별도 가정이면 8 KiB 쓰기와 16 KiB 읽기입니다.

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

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
