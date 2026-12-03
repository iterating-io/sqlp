# TABLE ACCESS BY ROWID RANGE

:lo/:hi에 같은 세그먼트의 물리 구간 시작·끝 ROWID를 넣습니다. 이 이름은 ROWID 범위 접근이나 ROWID 기준 병렬 분할에서 볼 수 있으며 일반 SQL이 다른 경로를 선택할 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ pad
FROM plan_emp
WHERE rowid BETWEEN CHARTOROWID(:lo) AND CHARTOROWID(:hi);
```

## 행 수와 블록 접근

모델에서 연속 블록 2개의 첫 슬롯부터 마지막 슬롯까지 지정한 경우 80행과 2개 데이터 블록 방문입니다. 실제 결과를 PK 값 범위로 추정하지 말고 ROWID로 경계를 검증합니다.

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
