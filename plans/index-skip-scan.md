# INDEX SKIP SCAN

복합 인덱스의 선두 STATUS 조건이 없어 A와 B의 논리 구간을 각각 탐색합니다. 두 경우 중 B에서만 SAL=1001이 나옵니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_ss(e plan_emp_sd_ix) */ status, sal
FROM plan_emp e
WHERE sal = 1001;
```

## 행 수와 블록 접근

두 구간 각각 루트 1과 리프 1을 얻는다면 2 × 2 = 4 gets, 1행입니다. 루트 재사용과 키 분포에 따라 실제 get은 달라집니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

해당 access 줄과 자식 인덱스 줄의 Starts, A-Rows, Buffers를 확인합니다. 범위 조건은 access/filter 중 어디에 나타나는지, 필요한 컬럼이 인덱스에서 모두 나오는지는 Projection과 TABLE ACCESS 유무로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[접근 경로](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
