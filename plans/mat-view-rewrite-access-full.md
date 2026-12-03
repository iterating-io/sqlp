# MAT_VIEW REWRITE ACCESS FULL

미리 계산된 MV를 full scan하여 원본 집계를 대체합니다. [MV 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics rewrite(plan_dept_mv) */ dept_id, SUM(sal)
FROM plan_emp
GROUP BY dept_id;
```

## 행 수와 블록 접근

원본 10,000행과 250 gets 모델에 대해 MV 10행이 한 블록이라면 1 get과 10행입니다. MV 갱신 비용은 별도입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

계획의 Name이 실제 MV인지 확인하고 NOREWRITE 실행과 같은 결과인지 대조합니다. 직접 참조하는 비교 SQL의 경우 Name과 access 방식만 확인합니다. 재작성 가능 여부는 EXPLAIN_REWRITE로 조회합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Materialized View 재작성](https://docs.oracle.com/en/database/oracle/oracle-database/19/dwhsg/basic-query-rewrite-materialized-views.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
