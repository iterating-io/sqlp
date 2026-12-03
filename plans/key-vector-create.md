# KEY VECTOR CREATE

벡터 집계 변환은 차원 키를 내부의 조밀한 키에 매핑하고 fact 쪽에 전달할 수 있습니다. 작은 스키마에서는 실제 벡터 변환이 생기는지 확인해야 합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics vector_transform */ d.dept_name, SUM(e.sal)
FROM plan_emp e
JOIN plan_dept d ON d.dept_id=e.dept_id
WHERE d.dept_id<=3
GROUP BY d.dept_name;
```

## 행 수와 블록 접근

부서 필터 3행, 출력 집계 3행. D 1 get, 내부 ID 슬롯을 4B씩 놓으면 12B가 키 식별자 예시이고 매핑 구조 자체는 별도입니다.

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
