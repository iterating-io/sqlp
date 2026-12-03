# PX SEND PARTITION (KEY)

출력 HIRED로 어느 대상 파티션을 변경할지 정합니다. 큐 분배는 대상의 로컬 작업을 가능하게 합니다. 측정 뒤 ROLLBACK합니다. [파티션 실습](선택-기능-실습.md)

## SQL 예제

```sql
INSERT /*+ gather_plan_statistics enable_parallel_dml append parallel(plan_emp_p 4) */ INTO plan_emp_p SELECT /*+ parallel(e 4) */ *
FROM plan_emp e
WHERE e.id <= 80;
```

## 행 수와 블록 접근

입력 80행, 모두 첫 파티션입니다. 원본 PK·heap 4 gets 가정. 행을 160B로 놓으면 단순 전송 페이로드는 12,800B입니다.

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
