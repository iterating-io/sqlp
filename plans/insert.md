# INSERT / LOAD TABLE CONVENTIONAL

SELECT가 공급하는 행을 기존 테이블에 일반 경로로 삽입합니다. 실행 후 측정하고 ROLLBACK합니다.

## SQL 예제

```sql
INSERT /*+ gather_plan_statistics */ INTO plan_target SELECT id, sal
FROM plan_emp
WHERE id BETWEEN 6 AND 10;
```

## 행 수와 블록 접근

원본 PK 2 + heap 1 = 3 CR gets 모델, 입력·삽입 5행. 대상 current 접근, PK 유지, redo, undo는 별도입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

대상 줄의 Starts, A-Rows, Buffers와 부가 통계를 [실행 통계](실행-통계.md)의 방법으로 캡처합니다. 세션 통계를 비교할 때는 대상 커서 호출과 재귀 호출의 범위를 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[실행 계획 출력](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/generating-and-displaying-execution-plans.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
