# PX RECEIVE

생산자 PX SEND가 TQ로 보낸 데이터를 받습니다. 계획의 TQ 번호와 IN-OUT을 이어서 봅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics parallel(4) leading(d e) use_hash(e) pq_distribute(e hash hash) */ d.dept_name, SUM(e.sal)
FROM plan_dept d
JOIN plan_emp e ON e.dept_id=d.dept_id
GROUP BY d.dept_name;
```

## 행 수와 블록 접근

10,000행이 한 번 전송되면 수신합계도 10,000행인 모델입니다. 생산·소비 양쪽을 합하면 전송량이 중복됩니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +PARTITION +PARALLEL +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Pstart/Pstop과 자식 Starts로 선택된 범위를 읽습니다. 병렬 계획에서는 TQ, IN-OUT 및 PQ Distrib를 보고, 큐별 생산·소비 행과 바이트를 별도로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[병렬 성능 계측](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/monitor-parallel-performance.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
