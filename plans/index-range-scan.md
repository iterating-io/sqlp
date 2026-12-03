# INDEX RANGE SCAN

시작 키 위치로 내려간 뒤 끝 키까지 잎을 따라갑니다. 범위 경계와 인덱스 레벨에서 적용하는 필터는 Predicate Information으로 확인합니다.

## SQL 예제

```sql
SELECT /*+ gather_plan_statistics index(e plan_emp_pk) */ id
FROM plan_emp e
WHERE id BETWEEN 1001 AND 1250;
```

## 행 수와 블록 접근

1001–1200, 1201–1250의 리프 2개 + 루트 1개 = 3 gets, 250행, heap 0 gets입니다.

[실습 데이터](실습-데이터.md)의 기본 배치와 위 조건을 사용한 계산입니다. 예제 SQL의 실제 접근 경로는 통계, 버전, 실행 환경에 따라 달라질 수 있습니다.

## 계획과 포함 통계 예

```text
INDEX RANGE SCAN PLAN_EMP_PK  Starts 1  A-Rows 250  Buffers 3
```

## 실행 통계 확인

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(
  NULL, NULL, 'ALLSTATS LAST +PREDICATE +ALIAS +NOTE +HINT_REPORT'
));
```

예제 실행 직후에 조회합니다. 도구가 다른 SQL을 실행했다면 대상 SQL_ID와 CHILD_NUMBER를 지정합니다.

해당 access 줄과 자식 인덱스 줄의 Starts, A-Rows, Buffers를 확인합니다. 범위 조건은 access/filter 중 어디에 나타나는지, 필요한 컬럼이 인덱스에서 모두 나오는지는 Projection과 TABLE ACCESS 유무로 확인합니다.

[컬럼, 단위, 원시 통계 조회 SQL](실행-통계.md)

[접근 경로](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html) · [PLAN_TABLE 연산 표](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)

## 범위와 테이블 접근이 비용에 미치는 영향

모델에서는 두 리프에 200행과 50행이 있습니다. 상위에서 같은 범위의 PAD까지 요구하면 ID 1001–1240이 정확히 6개 데이터 블록을 차지하고 1241–1250이 새 블록 하나에 있습니다. 테이블 블록을 한 번씩 얻는 경우 인덱스 3 + 테이블 7 = 10 gets입니다. ID가 다른 물리 블록으로 흩어진 테이블에서는 같은 250행도 heap 방문 수가 다릅니다. [테이블 접근](table-access-by-index-rowid-batched.md)에서 파일·블록별 ROWID 집계를 참고합니다.
