# WINDOW SORT

분석 함수가 요구하는 파티션·정렬 키 순서로 준비한 다음 순위를 계산합니다. 결과를 사용자에게 정렬해서 내보내려면 바깥 ORDER BY를 사용합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics full(e) */ id, ROW_NUMBER() OVER (PARTITION BY dept_id
ORDER BY sal DESC, id) rn
FROM plan_emp e;
```

## 행 수와 블록 접근

10개 파티션 × 1,000행, 총 10,000행 입력 및 출력, heap 250 gets. 각 부서 안에 순위 1–1,000이 생깁니다.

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
