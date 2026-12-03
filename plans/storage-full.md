# TABLE ACCESS STORAGE FULL

Exadata에서 storage predicate·projection offload 후보가 보이는 스캔입니다. Smart Scan 발생 여부는 런타임 지표로 확인합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ SUM(sal)
FROM plan_emp e
WHERE sal > 9000;
```

## 행 수와 블록 접근

조건 매치 1,000행과 집계 1행(9,500,500). 250×8 KiB = 2,048,000B 원본 모델, SAL을 8B×1,000으로 놓으면 8,000B의 반환 페이로드 모델입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

V$SQL의 IO_CELL_OFFLOAD_ELIGIBLE_BYTES, IO_CELL_OFFLOAD_RETURNED_BYTES, IO_INTERCONNECT_BYTES를 같은 child의 실행 전후 비교로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[실행 계획 출력](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Exadata 계측](https://docs.oracle.com/en/engineered-systems/exadata-database-machine/sagug/v-views.html)
