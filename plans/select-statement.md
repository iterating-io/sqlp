# SELECT STATEMENT

쿼리의 최상위 노드입니다. 아래에서 결과 행을 받아 fetch 호출에 공급합니다. 실행된 계획에서 Id 0과 해당 statement 통계를 봅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ pad
FROM plan_emp
WHERE id=42;
```

## 행 수와 블록 접근

1행. PK 2와 heap 1을 포함해 3 gets. Id 0 및 자식의 포함 통계를 더하면 중복됩니다. 예상 비용과 경과 시간은 통계 문서의 단위로 확인합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

대상 줄의 Starts, A-Rows, Buffers와 부가 통계를 [실행 통계](실행-통계.md)의 방법으로 캡처합니다. 세션 통계를 비교할 때는 대상 커서 호출과 재귀 호출의 범위를 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[실행 계획 출력](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
