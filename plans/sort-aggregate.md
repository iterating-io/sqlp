# SORT AGGREGATE

GROUP BY가 없는 단일 그룹의 집계 상태를 만들고 갱신합니다. 이 예의 집계 함수는 입력 정렬 없이 계산 가능합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ COUNT(*), MIN(sal), SUM(sal)
FROM plan_emp e;
```

## 행 수와 블록 접근

10,000행 → 1행 (10000, 1, 50005000), heap 250 gets. 빈 입력이면 COUNT(*)=0, MIN·SUM은 NULL인 한 행입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
SORT AGGREGATE                Starts 1  A-Rows     1  Buffers 250
  TABLE ACCESS FULL PLAN_EMP  Starts 1  A-Rows 10000  Buffers 250
```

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
