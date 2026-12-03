# FILTER

부서 후보를 읽고 상관 서브쿼리의 참·거짓으로 내보낼지 결정합니다. 필터가 별도 노드 없이 접근 노드에 붙는 계획도 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ d.dept_id
FROM plan_dept d
WHERE EXISTS (SELECT /*+ no_unnest index(e plan_emp_dept_ix) */ 1
FROM plan_emp e
WHERE e.dept_id = d.dept_id);
```

## 행 수와 블록 접근

부서 12개 각각을 검사하고 10개를 남깁니다. 부서 full scan 1 + probe 12×2 = 25 gets 가정. 서브쿼리의 Starts와 A-Rows로 실제 반복을 확인합니다.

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
