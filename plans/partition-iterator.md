# PARTITION RANGE ITERATOR / PARTITION ... ITERATOR

범위의 파티션을 순회하며 같은 접근 경로를 실행합니다. 실행 중 결정되면 Pstart/Pstop에 KEY가 보일 수 있습니다. [파티션 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(p) */ pad
FROM plan_emp_p p
WHERE hired >= DATE '2024-02-01' AND hired < DATE '2024-04-01';
```

## 행 수와 블록 접근

Pstart=2, Pstop=3, 5,000행. 2×63 = 126 gets와 하위 Starts 2의 직렬 모델입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
PARTITION RANGE ITERATOR         Pstart 2 Pstop 3  A-Rows 5000
  TABLE ACCESS FULL PLAN_EMP_P   Starts 2           Buffers 126
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +PARTITION +PARALLEL +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Pstart/Pstop과 자식 Starts로 선택된 범위를 읽습니다. 병렬 계획에서는 TQ, IN-OUT 및 PQ Distrib를 보고, 큐별 생산·소비 행과 바이트를 별도로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Oracle 파티션 가지치기](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/partition-pruning.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)

## 바인드에서 선택한 파티션 확인

같은 조건을 날짜 바인드 `:lo`와 `:hi`로 실행하고 2월 1일, 4월 1일을 넣습니다. 범위가 실행 중 결정되면 Pstart/Pstop에 KEY가 보일 수 있습니다. 직렬로 두 파티션을 찾은 모델은 하위 Starts 2, A-Rows 5,000, 평균 2,500행/시작입니다. 실제 분배는 파티션별 행 수나 하위 조건에 따라 달라집니다. [Oracle 파티션 가지치기](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/partition-pruning.html)
