# SORT GROUP BY ROLLUP

정렬된 그룹 경계에서 상세 집계와 소계 및 총계를 출력합니다. GROUPING_ID로 초집계가 만든 NULL을 구별합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ dept_id, region, SUM(sal), GROUPING_ID(dept_id, region) gid
FROM plan_emp e
GROUP BY ROLLUP(dept_id, region);
```

## 행 수와 블록 접근

부서별 지역 2개 → 상세 20 + 부서 소계 10 + 총계 1 = 31행, 입력 10,000과 heap 250 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

바로 아래 자식의 A-Rows와 현재 줄의 A-Rows를 대조합니다. OMem, 1Mem, Used-Mem, Used-Tmp 및 LAST_EXECUTION을 확인해 메모리 내 수행과 TEMP 사용을 구분합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[SQL 작업 영역 통계](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQL_WORKAREA.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
