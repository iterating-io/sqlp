# SORT JOIN

병합 조인에서 쓰는 키 순서로 입력을 정리합니다. 오른쪽 노드의 Starts는 조인에서 해당 행 원천을 다시 호출하는 동작도 반영할 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics leading(d e) use_merge(e) full(d) full(e) */ d.dept_id, e.pad
FROM plan_dept d
JOIN plan_emp e ON e.dept_id = d.dept_id;
```

## 행 수와 블록 접근

10,000행 정렬 입력, 128B씩 1,280,000B 모델. 자식 스캔이 한 번이면 250 gets입니다. 부모 Starts를 테이블 스캔 횟수로 그대로 해석하지 않습니다.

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
