# NESTED LOOPS OUTER

부서 10은 매칭 직원을 모두 내보내고, 11·12는 매치가 없어 NULL 확장 행을 한 건씩 반환합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) use_nl(e) index(e plan_emp_dept_ix) */ d.dept_id, e.pad
FROM plan_dept d
LEFT
JOIN plan_emp e ON e.dept_id = d.dept_id
WHERE d.dept_id >= 10;
```

## 행 수와 블록 접근

outer 3행, inner Starts 3, inner A-Rows 1,000, 조인 1,002행. 부서 1 + (7+250) + 실패 탐색 2×2 = 262 gets 모델입니다.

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
