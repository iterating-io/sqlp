# JOIN FILTER USE

probe 행을 필터에 검사하고 잠재 매치만 실제 조인에 전달합니다. 필터 이름과 probe의 access·filter 조건을 확인합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics parallel(4) leading(d e) use_hash(e) px_join_filter(e) */ COUNT(*)
FROM plan_dept d
JOIN plan_emp e ON e.dept_id=d.dept_id
WHERE d.dept_id<=3;
```

## 행 수와 블록 접근

probe 10,000행, 실제 매치 3,000행. 허위 양성 70이면 필터 출력 3,070행, 탈락 6,930행입니다. row-store full scan 모형 250 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

연산의 실제 이름과 대상 객체를 확인하고 A-Rows, Starts 및 Buffers를 비교합니다. 장비·저장 형식 전용 수치는 [실행 통계](실행-통계.md)에서 별도로 조회합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[PLAN_TABLE Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
