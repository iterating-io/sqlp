# PX SEND ROUND-ROBIN

병렬 CTAS에서 생산자 행을 키 기준 없이 여러 소비자로 나눌 수 있습니다. 전용 실습 스키마에서 실행합니다.

## SQL 예제

```sql
CREATE TABLE plan_emp_px_copy PARALLEL 4 AS SELECT /*+ parallel(e 4) */ id, pad
FROM plan_emp e;
```

## 행 수와 블록 접근

10,000행, 균등하면 2,500행씩. 원본 250블록 방문 모형과 대상에 실제 기록한 블록을 구분합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

CTAS의 대상 SQL_ID를 찾아 실행 계획을 표시합니다. DDL의 실행 통계가 수집되지 않으면 세션 I/O 차이를 함께 사용합니다.

Pstart/Pstop과 자식 Starts로 선택된 범위를 읽습니다. 병렬 계획에서는 TQ, IN-OUT 및 PQ Distrib를 보고, 큐별 생산·소비 행과 바이트를 별도로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[병렬 성능 계측](https://docs.oracle.com/en/database/oracle/oracle-database/19/vldbg/monitor-parallel-performance.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
