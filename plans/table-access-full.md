# TABLE ACCESS FULL

HWM 아래의 스캔 범위를 읽으며 조건을 평가합니다. 이 예에서는 조건을 통과한 행의 PAD를 내보냅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ pad
FROM plan_emp e
WHERE sal <= 80;
```

## 행 수와 블록 접근

입력 후보 10,000행 → 80행. 블록 250개 × 1회 = 250 CR gets. 결과가 있는 2블록만 읽으려면 별도 접근 경로가 필요합니다. 조건은 `filter`에서 확인합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
TABLE ACCESS FULL PLAN_EMP   Starts 1  A-Rows 80  Buffers 250
```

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
