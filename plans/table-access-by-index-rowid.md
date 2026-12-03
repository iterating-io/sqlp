# TABLE ACCESS BY INDEX ROWID

인덱스에서 ROWID를 얻고 heap 블록의 슬롯에서 PAD를 가져옵니다. 인덱스 잎에 출력 컬럼까지 있으면 이 단계가 빠질 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index(e plan_emp_pk) */ pad
FROM plan_emp e
WHERE id = 42;
```

## 행 수와 블록 접근

인덱스 2 gets + heap 1 get = 3 gets, Starts 1, 1행입니다. 자식 2 gets와 부모 포함 3 gets를 합산하지 않습니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
TABLE ACCESS BY INDEX ROWID PLAN_EMP  Starts 1  A-Rows 1  Buffers 3
  INDEX UNIQUE SCAN PLAN_EMP_PK       Starts 1  A-Rows 1  Buffers 2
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
