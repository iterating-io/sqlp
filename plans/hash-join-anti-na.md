# HASH JOIN ANTI NA / ANTI SNA

NOT IN의 3값 논리를 유지합니다. 미매치 키 11·12도 우변에 NULL이 있으면 UNKNOWN이라 결과에서 빠집니다. NA와 SNA는 null-aware 계열이며 적용되는 형태는 조건과 nullable 쪽에 따라 달라집니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics */ d.dept_id
FROM plan_dept d
WHERE d.dept_id NOT IN (SELECT CASE WHEN e.id = 1 THEN NULL ELSE e.dept_id END
FROM plan_emp e);
```

## 행 수와 블록 접근

입력은 12행과 최대 10,000행, 출력 0행. 두 입력을 전부 full scan하면 251 gets 모델이며 NULL 발견 시 종료되는 분기의 실제 Starts와 읽기는 따로 확인합니다.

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
