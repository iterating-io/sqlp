# RECURSIVE WITH PUMP

앵커가 만든 행을 재귀 멤버의 입력으로 되돌려 더 이상 새 행이 없을 때까지 반복합니다. 계획에 RECURSIVE WITH가 붙은 UNION ALL과 PUMP가 나타날 수 있습니다.

## SQL 예제

```sql
WITH r(n) AS (SELECT 1
FROM dual
UNION ALL
SELECT n+1
FROM r
WHERE n<5) SELECT /*+ gather_plan_statistics */ n
FROM r;
```

## 행 수와 블록 접근

앵커 1행 + 재귀 생성 4행 = 5행, 기본 테이블 데이터 블록 0 gets 모델. 재귀 큐가 소비한 호출을 결과 행 수와 구별합니다.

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

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
