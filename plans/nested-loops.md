# NESTED LOOPS

부서를 읽고 부서마다 직원 인덱스를 다시 탐색합니다. 행 식별자와 테이블 접근을 나눠 두 개의 NESTED LOOPS로 표시하는 계획도 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) use_nl(e) index(e plan_emp_dept_ix) */ d.dept_name, e.pad
FROM plan_dept d
JOIN plan_emp e ON e.dept_id = d.dept_id
WHERE d.dept_id <= 3;
```

## 행 수와 블록 접근

outer 3행, 인덱스 Starts 3, 총 3,000행. 직원 인덱스 7 gets/부서, 각 부서가 250개 heap 블록을 한 번씩 얻고 부서 스캔이 1 get이면 1 + 3×(7+250) = 772 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
NESTED LOOPS                        Starts 1  A-Rows 3000  Buffers 772
  TABLE ACCESS FULL PLAN_DEPT       Starts 1  A-Rows    3  Buffers   1
  TABLE ACCESS BY INDEX ROWID       Starts 3  A-Rows 3000  Buffers 771
    INDEX RANGE SCAN PLAN_EMP_DEPT_IX  Starts 3  A-Rows 3000  Buffers 21
```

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

## 안쪽 읽기 비용이 커지는 지점

부서 1의 직원 ID는 1, 11, 21, …, 9991입니다. 모델의 heap 블록에 ID가 40개씩 들어 있으므로 블록마다 부서 1의 직원이 네 명씩 있습니다. 부서 1만 선택해도 데이터 블록 250개를 방문합니다. 동일한 블록을 다음 부서에서 다시 얻으면 논리 접근에 다시 포함됩니다. 세 부서에 걸쳐 고유 데이터 블록 수는 여전히 250개지만 부서당 블록을 한 번씩 얻으면 테이블 get은 750회입니다.

세 부서 결과의 PAD가 필요 없어 `e.dept_id`만 조회하고 인덱스로 완전히 커버하면 같은 계산에서 heap 750회를 뺀 22 gets입니다. 실제로는 조인 제거, 행 원천 순서 변화, 다른 접근 경로가 생길 수 있으므로 두 SQL의 Plan Hash와 Note, Projection을 비교합니다.
