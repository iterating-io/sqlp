# BITMAP CONVERSION FROM ROWIDS

B-tree에서 나온 ROWID들을 비트맵으로 바꿔 동일 주소 위치의 교집합 등을 구합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_combine(e plan_emp_dept_ix plan_emp_region_ix) */ pad
FROM plan_emp e
WHERE dept_id = 1 AND region = 1;
```

## 행 수와 블록 접근

입력 ROWID가 1,000개와 2,500개라면 변환 뒤 교집합은 500행이고, 변환 자체의 heap gets는 0입니다. B-tree 7+15와 heap 250개 각 1회를 가정하면 272 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

각 인덱스의 Buffers를 먼저 보고, 상위에서 ROWID를 변환해 heap까지 들어가는지 확인합니다. 비트맵 row source의 A-Rows, 표시된 비트 수, 최종 출력 행 수를 각각 기록합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[비트맵 접근 경로](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
