# HASH JOIN OUTER

이 방향의 행 원천에서 왼쪽 행을 보존하며 매치가 없는 왼쪽 키의 오른쪽 값을 NULL로 채웁니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) use_hash(e) full(d) full(e) */ d.dept_name, e.pad
FROM plan_dept d
LEFT
JOIN plan_emp e ON e.dept_id = d.dept_id;
```

## 행 수와 블록 접근

10,000개 매치 + NULL 확장 2 = 10,002행. 두 스캔은 251 gets, build와 probe의 실제 메모리는 Used-Mem으로 확인합니다.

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
