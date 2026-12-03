# TABLE ACCESS BY USER ROWID

먼저 `SELECT ROWIDTOCHAR(rowid) FROM plan_emp WHERE id=42`로 얻은 값을 :rid에 넣습니다. 제공받은 물리 주소의 파일·블록·슬롯으로 접근합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ pad
FROM plan_emp
WHERE rowid = CHARTOROWID(:rid);
```

## 행 수와 블록 접근

유효한 ROWID 하나에서 1행, 테이블 1 get, 인덱스 0 gets입니다. ROWID 취득 SQL은 별도 실행이므로 비용에서 분리합니다.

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
