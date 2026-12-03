# MERGE JOIN ANTI

정렬된 두 입력에서 보존 키가 상대 입력에 존재하지 않을 때 출력합니다. 이 실습의 비교 키는 양쪽 모두 NOT NULL입니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ d.dept_id
FROM plan_dept d
WHERE d.dept_id NOT IN (SELECT /*+ merge_aj */ e.dept_id
FROM plan_emp e);
```

## 행 수와 블록 접근

결과 2행. 양쪽 full scan 251 gets. 정렬이 메모리에 들어가는 모델에서는 TEMP I/O 0입니다.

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
