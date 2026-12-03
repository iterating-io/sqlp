# RESULT CACHE

자격을 충족하고 결과를 저장할 수 있으면 SQL 결과를 재사용합니다. 데이터 변경, 파라미터, 메모리 상황에 따라 재사용 여부가 달라집니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics result_cache full(e) */ SUM(sal)
FROM plan_emp e;
```

## 행 수와 블록 접근

첫 실행이 캐시 미스라면 heap 250 gets로 1행(50,005,000)을 계산합니다. 히트로 하위 스캔을 건너뛰면 기초 테이블 0 gets 모델, 하위 Starts를 양쪽에서 비교합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Predicate Information과 Query Block Name을 함께 보고 어떤 조건을 어느 가지에 적용했는지 확인합니다. 가지마다 A-Rows·Starts·Buffers를 기록하며, 재사용 행 원천의 원본 재실행 여부를 대조합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html) · [Oracle Result Cache](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgdba/tuning-result-cache.html)
