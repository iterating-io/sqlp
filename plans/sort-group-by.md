# SORT GROUP BY

키 순서로 행을 정리하고 같은 키의 합계를 계산합니다. 정렬과 그룹화가 한 노드에 나타나는지는 실제 계획을 확인합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ dept_id, SUM(sal)
FROM plan_emp e
GROUP BY dept_id
ORDER BY dept_id;
```

## 행 수와 블록 접근

입력 10,000행 → 10행, heap 250 gets. 부서 1은 ID 1,11,…,9991을 합해 4,996,000입니다. 정렬 레코드 24B/행을 가정하면 240,000B가 입력됩니다.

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
