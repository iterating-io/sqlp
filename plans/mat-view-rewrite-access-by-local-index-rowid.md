# MAT_VIEW REWRITE ACCESS BY LOCAL INDEX ROWID

파티션 MV와 로컬 인덱스를 가진 별도 환경에서 로컬 인덱스로 얻은 ROWID를 사용합니다. 공통 heap MV는 재작성 질의의 예입니다. [MV 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics rewrite(plan_dept_mv) */ dept_id, SUM(sal)
FROM plan_emp
WHERE dept_id=1
GROUP BY dept_id;
```

## 행 수와 블록 접근

잘라낸 한 파티션에서 로컬 인덱스 높이 2와 대상 데이터 블록 1을 가정하면 3 gets, 1행입니다.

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
