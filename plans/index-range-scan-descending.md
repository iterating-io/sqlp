# INDEX RANGE SCAN DESCENDING

상한 키에서 시작해 인덱스 순서를 거꾸로 순회합니다. 전체 SQL의 정렬을 생략하는지는 계획에 SORT ORDER BY가 있는지 확인합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_desc(e plan_emp_pk) */ id
FROM plan_emp e
WHERE id BETWEEN 1001 AND 1250
ORDER BY id DESC;
```

## 행 수와 블록 접근

1250–1201과 1200–1001의 리프 2개 + 루트 1개 = 3 gets, 250행. 정렬을 대체하면 별도 sort 작업 영역이 없습니다.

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
