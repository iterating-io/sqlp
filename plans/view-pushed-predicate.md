# VIEW PUSHED PREDICATE

상위 조인 키를 병합되지 않은 뷰 내부로 내려 해당 부서만 집계할 수 있습니다. 바깥 행마다 뷰가 반복 시작하는지 확인합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d v) use_nl(v) push_pred(v) */ d.dept_id, v.s
FROM plan_dept d
JOIN (SELECT /*+ no_merge */ dept_id, SUM(sal) s
FROM plan_emp
GROUP BY dept_id) v ON v.dept_id=d.dept_id
WHERE d.dept_id<=3;
```

## 행 수와 블록 접근

3개의 뷰 실행을 가정하면 Starts 3, 각 내부 1,000행 및 출력 1행, 총 3행입니다. 부서 스캔 1, 각 뷰 인덱스 7과 heap 블록 250개 1회라면 772 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

Predicate Information과 Query Block Name을 함께 보고 어떤 조건을 어느 가지에 적용했는지 확인합니다. 가지마다 A-Rows·Starts·Buffers를 기록하며, 재사용 행 원천의 원본 재실행 여부를 대조합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[쿼리 변환](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/query-transformations.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
