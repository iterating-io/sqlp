# SORT ORDER BY

자식에서 결과 후보를 받은 뒤 정렬 키 순서로 반환합니다. 이미 올바른 순서가 공급되면 옵티마이저가 이 단계를 생략할 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ id, pad
FROM plan_emp e
ORDER BY sal DESC, id;
```

## 행 수와 블록 접근

10,000행 → 10,000행, heap 250 gets. 정렬 레코드 128 B/행 가정 시 입력 1,280,000 B(1.22 MiB), 메모리 내에서는 TEMP 0입니다. 8 KiB 블록 160개를 썼다가 한 번 읽는 예라면 각각 1.25 MiB입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

바로 아래 자식의 A-Rows와 현재 줄의 A-Rows를 대조합니다. OMem, 1Mem, Used-Mem, Used-Tmp 및 LAST_EXECUTION을 확인해 메모리 내 수행과 TEMP 사용을 구분합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[SQL 작업 영역 통계](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-SQL_WORKAREA.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
