# PARTITION RANGE JOIN-FILTER / PART JOIN FILTER CREATE

조인 입력을 기반으로 큰 테이블의 파티션을 실행 중 제외하는 방식입니다. 실제 SQL이 Bloom 기반 가지치기, 서브쿼리 가지치기, 또는 다른 접근을 고르는지 확인합니다. [파티션 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics parallel(4) leading(d p) use_hash(p) */ SUM(p.sal)
FROM (SELECT DISTINCT hired
FROM plan_emp
WHERE id BETWEEN 2501 AND 5000) d
JOIN plan_emp_p p ON p.hired=d.hired;
```

## 행 수와 블록 접근

작은 입력의 날짜는 2월 1개입니다. 2번 파티션만 남으면 fact 2,500행, 63블록 모형. 네 곳을 전부 읽는 252블록 모델과 비교하고 빌드 쪽 읽기를 별도 계측합니다.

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
