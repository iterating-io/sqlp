# VECTOR GROUP BY / KEY VECTOR USE

스타 질의 변환에서 차원 키를 벡터로 매핑해 fact를 읽는 동안 집계합니다. KEY VECTOR CREATE/USE가 나타날 수 있습니다. 실제 후보에는 기능 조건과 충분한 데이터가 필요합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics vector_transform */ d.dept_name, SUM(e.sal)
FROM plan_emp e
JOIN plan_dept d ON d.dept_id = e.dept_id
GROUP BY d.dept_name;
```

## 행 수와 블록 접근

이 SQL은 10,000개 fact 행을 10그룹으로 줄입니다. 두 heap을 한 번씩 방문하는 row-store 기준은 251 gets, 열 저장소에서는 IM 통계가 별도로 필요합니다.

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
