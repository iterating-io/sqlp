# BITMAP KEY ITERATION

스타 변환이 선택되면 차원에서 나온 키마다 fact의 비트맵을 찾고 보통 MERGE로 결합합니다. 예제는 스타 필터의 형태이며 작은 데이터에서는 다른 계획이 나올 수 있습니다. [비트맵 실습](선택-기능-실습.md)

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics star_transformation */ COUNT(*)
FROM plan_emp_b b
JOIN plan_dept d ON d.dept_id = b.dept_id
WHERE d.dept_id IN (1, 2, 3) AND b.region = 1;
```

## 행 수와 블록 접근

키 3개에서 1,000행씩 3,000을 표시하고 지역 1과 교집합을 취하면 1,000행이 남습니다. 키별 인덱스 2 gets 가정 시 반복 부분 6 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

각 인덱스의 Buffers를 먼저 보고, 상위에서 ROWID를 변환해 heap까지 들어가는지 확인합니다. 비트맵 row source의 A-Rows, 표시된 비트 수, 최종 출력 행 수를 각각 기록합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[비트맵 접근 경로](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)
