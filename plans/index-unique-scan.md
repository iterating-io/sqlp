# INDEX UNIQUE SCAN

유일 인덱스의 전체 키를 등호 조건으로 찾아 리프 엔트리 최대 한 건을 반환합니다. 이 예에서 출력 ID도 리프에 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index(e plan_emp_pk) */ id
FROM plan_emp e
WHERE id = 1001;
```

## 행 수와 블록 접근

루트 1 + 리프 1 = 2 gets, hit 1행. ID=10001을 같은 높이의 트리에서 검사하면 같은 두 블록을 얻고 0행일 수 있습니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
INDEX UNIQUE SCAN PLAN_EMP_PK  Starts 1  A-Rows 1  Buffers 2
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
