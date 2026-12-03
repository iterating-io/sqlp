# HASH GROUP BY PIVOT

암묵적 그룹 키 DEPT_ID마다 PIVOT 값별 집계 상태를 해시로 관리합니다. 일부 계획은 조건식 집계나 다른 변형을 사용합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ *
FROM (SELECT dept_id, status, sal
FROM plan_emp) PIVOT (SUM(sal) FOR status IN ('A' AS a, 'B' AS b));
```

## 행 수와 블록 접근

10,000행 → 10행. 부서 1은 A=NULL, B=4,996,000. full scan 250 gets와 그룹 10 × 출력 집계 슬롯 2를 가정합니다.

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
