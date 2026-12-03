# INDEX FAST FULL SCAN

세그먼트를 스캔해 리프 엔트리의 ID를 꺼냅니다. 키 순서대로 잎 링크를 따라가는 요구가 없어 멀티블록 읽기나 병렬화가 가능합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_ffs(e plan_emp_pk) */ id
FROM plan_emp e;
```

## 행 수와 블록 접근

루트 1과 리프 50이 스캔 범위라고 단순화하면 51개 인덱스 블록 방문과 10,000행입니다. 연속 블록 50개를 10개씩 물리 읽는 별도 예라면 50블록은 5요청입니다.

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
