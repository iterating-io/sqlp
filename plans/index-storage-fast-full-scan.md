# INDEX STORAGE FAST FULL SCAN

Exadata에서 인덱스 세그먼트 스캔에 storage 경로가 선택되는 형태입니다. 인덱스의 키 순서는 결과 정렬을 보장하지 않습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_ffs(e plan_emp_pk) */ COUNT(id)
FROM plan_emp e;
```

## 행 수와 블록 접근

결과 1행(10,000). 인덱스 51블록 × 8 KiB = 417,792B의 단순 범위 모형입니다. 스토리지와 DB 간 실제 바이트는 별도 계측합니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

스토리지 offload 통계의 이름과 단위를 [실행 통계](실행-통계.md)에서 확인합니다. 스캔 이름만으로 전송 절감량을 계산할 수 없습니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[PLAN_TABLE Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
