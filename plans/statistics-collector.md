# STATISTICS COLLECTOR

adaptive 계획에서 외부 입력의 행을 세고 일정 분량을 보관해 준비된 조인 가지 선택에 사용합니다. 실제 단일 SQL에서 adaptive 계획이 생기는지는 옵티마이저에 따릅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ d.dept_name, e.pad
FROM plan_dept d
JOIN plan_emp e ON e.dept_id=d.dept_id
WHERE d.dept_id <= :n;
```

## 행 수와 블록 접근

:n=3이면 부서 3행과 조인 3,000행입니다. 예시 NL 772 gets와 양쪽 full hash 251 gets는 다른 경로 비용입니다. +ADAPTIVE의 비활성 가지 및 실제 Starts를 확인합니다.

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

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Oracle 적응형 실행 계획](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-optimizer-concepts.html)
