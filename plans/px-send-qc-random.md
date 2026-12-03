# PX SEND QC (RANDOM)

작업자 결과를 QC에 순서 제약 없이 전달합니다. 병렬 통계는 실제 생산자 집합에서 수집합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics parallel(e 4) full(e) */ id, pad
FROM plan_emp e;
```

## 행 수와 블록 접근

4작업자에 고르게 할당하면 생산 2,500행씩, QC 10,000행. 128B/행 예의 전송 페이로드는 1,280,000B입니다.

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
