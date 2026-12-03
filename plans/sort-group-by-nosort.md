# SORT GROUP BY NOSORT

키가 이미 그룹화 가능한 순서로 들어오면 경계가 바뀔 때 그룹 결과를 제출합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_asc(e plan_emp_dept_ix) */ dept_id, COUNT(*)
FROM plan_emp e
GROUP BY dept_id
ORDER BY dept_id;
```

## 행 수와 블록 접근

인덱스 루트 1 + 리프 50을 가정하면 51 gets, heap 0. 10,000행 → 10행. 정렬용 TEMP 0인 경로를 확인합니다.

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
