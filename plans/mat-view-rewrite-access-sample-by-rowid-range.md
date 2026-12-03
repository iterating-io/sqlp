# MAT_VIEW REWRITE ACCESS SAMPLE BY ROWID RANGE

재작성 MV를 ROWID 범위 및 블록 표본 경로로 읽는 공식 옵션이며, SQL은 MV를 직접 읽어 표본을 비교합니다. [MV 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics parallel(m 4) full(m) */ dept_id
FROM plan_dept_mv SAMPLE BLOCK (10) SEED (42) m;
```

## 행 수와 블록 접근

MV가 단일 10행 블록이면 10% 블록 표본의 기대값은 1행입니다. 모형에서 선택된 블록은 0개 또는 1개입니다.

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
