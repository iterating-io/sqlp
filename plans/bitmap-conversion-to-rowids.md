# BITMAP CONVERSION TO ROWIDS

켜진 비트를 ROWID로 바꿔 table access가 가져갈 수 있게 합니다. [비트맵 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index(b plan_emp_b_region_bix) */ pad
FROM plan_emp_b b
WHERE region = 1;
```

## 행 수와 블록 접근

2,500개 비트 → ROWID 2,500개 → 2,500행. 변환 자체의 데이터 블록 get 0, 대상 heap 250블록을 한 번씩 읽는 모델은 table gets 250입니다.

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
