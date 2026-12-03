# PX SEND PARTITION (ROWID)

병렬 DELETE에서 대상 행의 ROWID를 사용해 파티션별 작업으로 분배할 수 있습니다. 측정 후 ROLLBACK합니다. [파티션 실습](선택-기능-실습.md)

## SQL 예제

```sql
DELETE /*+ gather_plan_statistics enable_parallel_dml parallel(p 4) */
FROM plan_emp_p p
WHERE hired=DATE '2024-02-01' AND id<=2600;
```

## 행 수와 블록 접근

정확히 ID 2501~2600의 100행을 삭제합니다. 파티션 full scan 모델 63 gets. 16B/ROWID 페이로드 가정은 1,600B이고 대상 current·undo·redo는 따로 봅니다.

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
