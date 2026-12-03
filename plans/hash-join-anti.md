# HASH JOIN ANTI

해시 탐색 결과 매치가 없는 보존 쪽 행만 내보냅니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ d.dept_id
FROM plan_dept d
WHERE NOT EXISTS (SELECT /*+ hash_aj */ 1
FROM plan_emp e
WHERE e.dept_id = d.dept_id);
```

## 행 수와 블록 접근

후보 12 중 매치 10을 제외하여 2행. full scan 두 번 251 gets를 가정합니다. 결과 2행을 얻더라도 해시 입력은 클 수 있습니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

양쪽 자식과 부모의 Starts, A-Rows, Buffers를 함께 기록합니다. 반복 탐색이면 안쪽 A-Rows/Starts를 E-Rows와 비교합니다. 해시·정렬 작업 영역의 LAST_EXECUTION과 TEMP도 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[Oracle 조인](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/joins.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
