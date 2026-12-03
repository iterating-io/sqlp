# WINDOW BUFFER

윈도우 프레임이 미래 행도 참조하므로 상태를 유지하고 필요한 만큼 다음 행을 확인합니다. 실제 계획은 입력 순서와 윈도우 구현에 따라 WINDOW SORT 등으로 표시될 수 있습니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index_asc(e plan_emp_pk) */ id, SUM(id) OVER (ORDER BY id ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING) AS nearby_sum
FROM plan_emp e;
```

## 행 수와 블록 접근

10,000행을 읽어 10,000행을 냅니다. 첫 행 SUM=6, 세 번째 SUM=15, 끝 행 SUM=29,997. ordered PK 51 gets 및 heap 0인 모형입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

상위 제한 줄의 A-Rows뿐 아니라 하위 접근 줄의 A-Rows, Starts, Buffers도 기록합니다. 입력 전체 정렬과 정렬된 입력에서의 조기 종료를 구별합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[SELECT의 분석·행 제한 구문](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/SELECT.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
