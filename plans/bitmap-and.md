# BITMAP AND

공통 ROWID 위치에서 두 비트가 모두 1일 때 남깁니다. 지역 2의 ID는 모두 짝수입니다. [비트맵 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_combine(b plan_emp_b_status_bix plan_emp_b_region_bix) */ pad
FROM plan_emp_b b
WHERE status = 'A' AND region = 2;
```

## 행 수와 블록 접근

5,000과 2,500에서 2,500을 남깁니다. 각 인덱스 3 gets, 결과가 전 heap 250블록에 있고 블록별로 한 번 읽으면 총 256 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
TABLE ACCESS BY INDEX ROWID PLAN_EMP_B
  BITMAP CONVERSION TO ROWIDS     2500 ROWIDs
    BITMAP AND                   2500 matching bits
      BITMAP INDEX SINGLE VALUE  STATUS = A
      BITMAP INDEX SINGLE VALUE  REGION = 2
```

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
