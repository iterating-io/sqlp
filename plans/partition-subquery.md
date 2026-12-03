# PARTITION RANGE SUBQUERY

서브쿼리 결과에서 필요한 파티션을 찾는 동적 가지치기입니다. 실제 계획에서는 파티션 반복과 함께 KEY(SQ) 등으로 표시될 수 있습니다. [파티션 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(p) */ pad
FROM plan_emp_p p
WHERE hired IN (SELECT hired
FROM plan_emp
WHERE id BETWEEN 2501 AND 5000);
```

## 행 수와 블록 접근

서브쿼리 2,500행이 날짜 1개로 축약됩니다. 방문한 fact 파티션 1개에서 2,500행 및 63 gets 모형입니다. 서브쿼리 쪽 gets는 별도입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +PARTITION +PARALLEL +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

연산의 실제 이름과 대상 객체를 확인하고 A-Rows, Starts 및 Buffers를 비교합니다. 장비·저장 형식 전용 수치는 [실행 통계](실행-통계.md)에서 별도로 조회합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Oracle 파티션 가지치기](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/partition-pruning.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
