# MERGE JOIN CARTESIAN

두 입력 사이에 조인 조건이 없으므로 모든 조합을 만듭니다. 작은 쪽 행 원천과 BUFFER SORT를 함께 볼 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) */ d.dept_id, e.pad
FROM plan_dept d
CROSS
JOIN plan_emp e
WHERE d.dept_id <= 3 AND e.id <= 5;
```

## 행 수와 블록 접근

3×5 = 15행. 부서 full scan 1, 직원 PK 2 및 heap 1, 입력을 한 번만 읽고 재사용하면 4 gets입니다. 버퍼 재소비와 원본 스캔 횟수를 구분합니다.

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
