# AND-EQUAL

두 단일 컬럼 인덱스에서 나온 ROWID 집합의 교집합을 사용합니다. 공식 표에 있는 경로이며 19c에서 이 SQL은 비트맵 변환이나 단일 인덱스와 필터를 택할 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ pad
FROM plan_emp
WHERE dept_id = 1 AND region = 1;
```

## 행 수와 블록 접근

1,000행과 2,500행의 ROWID가 들어가고 ID ≡ 1 (mod 20)인 500행이 남습니다. 두 인덱스 7+15 gets와 heap 250개를 한 번씩 얻는 가정이면 272 gets입니다.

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
