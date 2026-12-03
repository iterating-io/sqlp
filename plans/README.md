# Oracle 19c 실행 계획 연산

Oracle 19c `PLAN_TABLE` 공식 연산 표의 OPERATION·OPTIONS 조합과 대표적인 추가 행 원천을 정리했습니다. 같은 연산이 쿼리마다 다른 순서와 조합으로 나타납니다. RU·스토리지·에디션별 추가 행 원천은 해당 환경의 실행 커서에서 확인합니다.

1. [실습 데이터와 블록 모델](실습-데이터.md)에서 기본 스키마와 행 분포를 확인합니다.
2. [실행 통계](실행-통계.md)에서 Starts, E-Rows, A-Rows, Buffers, Cost, Reads/Writes, 메모리와 TEMP의 단위를 확인합니다.
3. 파티션이나 MV 등을 실행할 때 [선택 기능 실습](선택-기능-실습.md)의 해당 DDL을 적용합니다.

각 문서의 수치는 가정한 배치에서 계산한 예시입니다. 실습 SQL의 결과를 가져온 뒤 표시된 연산과 실행 통계를 직접 대조할 수 있습니다. 이번 문서 작업에서는 Oracle 인스턴스의 실측값을 확보하지 못했습니다.

[Oracle 19c PLAN_TABLE 연산 및 옵션](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-ref.html)

## 테이블과 인덱스 접근

- [TABLE ACCESS FULL](table-access-full.md)
- [TABLE ACCESS SAMPLE](table-access-sample.md)
- [TABLE ACCESS BY USER ROWID](table-access-by-user-rowid.md)
- [TABLE ACCESS BY ROWID RANGE](table-access-by-rowid-range.md)
- [TABLE ACCESS SAMPLE BY ROWID RANGE](table-access-sample-by-rowid-range.md)
- [TABLE ACCESS BY INDEX ROWID](table-access-by-index-rowid.md)
- [TABLE ACCESS BY INDEX ROWID BATCHED](table-access-by-index-rowid-batched.md)
- [TABLE ACCESS BY LOCAL INDEX ROWID](table-access-by-local-index-rowid.md)
- [TABLE ACCESS BY GLOBAL INDEX ROWID](table-access-by-global-index-rowid.md)
- [TABLE ACCESS CLUSTER](table-access-cluster.md)
- [TABLE ACCESS HASH](table-access-hash.md)
- [INDEX UNIQUE SCAN](index-unique-scan.md)
- [INDEX RANGE SCAN](index-range-scan.md)
- [INDEX RANGE SCAN DESCENDING](index-range-scan-descending.md)
- [INDEX FULL SCAN](index-full-scan.md)
- [INDEX FULL SCAN DESCENDING](index-full-scan-descending.md)
- [INDEX FAST FULL SCAN](index-fast-full-scan.md)
- [INDEX SKIP SCAN](index-skip-scan.md)
- [INDEX FULL SCAN (MIN/MAX)](index-full-scan-min-max.md)
- [INDEX RANGE SCAN (MIN/MAX)](index-range-scan-min-max.md)
- [INDEX JOIN SCAN (index$_join$ 뷰)](index-join-scan.md)
- [AND-EQUAL](and-equal.md)
- [FAST DUAL](fast-dual.md)

## 비트맵과 도메인 인덱스

- [BITMAP INDEX SINGLE VALUE](bitmap-index-single-value.md)
- [BITMAP INDEX RANGE SCAN](bitmap-index-range-scan.md)
- [BITMAP INDEX FULL SCAN](bitmap-index-full-scan.md)
- [BITMAP MERGE](bitmap-merge.md)
- [BITMAP AND](bitmap-and.md)
- [BITMAP OR](bitmap-or.md)
- [BITMAP MINUS](bitmap-minus.md)
- [BITMAP KEY ITERATION](bitmap-key-iteration.md)
- [BITMAP CONVERSION TO ROWIDS](bitmap-conversion-to-rowids.md)
- [BITMAP CONVERSION FROM ROWIDS](bitmap-conversion-from-rowids.md)
- [BITMAP CONVERSION COUNT](bitmap-conversion-count.md)
- [DOMAIN INDEX](domain-index.md)

## 조인

- [NESTED LOOPS](nested-loops.md)
- [NESTED LOOPS OUTER](nested-loops-outer.md)
- [NESTED LOOPS SEMI](nested-loops-semi.md)
- [NESTED LOOPS ANTI](nested-loops-anti.md)
- [HASH JOIN](hash-join.md)
- [HASH JOIN OUTER](hash-join-outer.md)
- [HASH JOIN RIGHT OUTER](hash-join-right-outer.md)
- [HASH JOIN FULL OUTER](hash-join-full-outer.md)
- [HASH JOIN SEMI](hash-join-semi.md)
- [HASH JOIN RIGHT SEMI](hash-join-right-semi.md)
- [HASH JOIN ANTI](hash-join-anti.md)
- [HASH JOIN RIGHT ANTI](hash-join-right-anti.md)
- [HASH JOIN ANTI NA / ANTI SNA](hash-join-anti-na.md)
- [MERGE JOIN](merge-join.md)
- [MERGE JOIN OUTER](merge-join-outer.md)
- [MERGE JOIN SEMI](merge-join-semi.md)
- [MERGE JOIN ANTI](merge-join-anti.md)
- [MERGE JOIN CARTESIAN](merge-join-cartesian.md)
- [BUFFER SORT](buffer-sort.md)

## 정렬과 집계

- [SORT ORDER BY](sort-order-by.md)
- [SORT JOIN](sort-join.md)
- [SORT UNIQUE](sort-unique.md)
- [HASH UNIQUE](hash-unique.md)
- [SORT GROUP BY](sort-group-by.md)
- [HASH GROUP BY](hash-group-by.md)
- [SORT GROUP BY NOSORT](sort-group-by-nosort.md)
- [SORT AGGREGATE](sort-aggregate.md)
- [HASH GROUP BY PIVOT](hash-group-by-pivot.md)
- [SORT GROUP BY PIVOT](sort-group-by-pivot.md)
- [SORT GROUP BY ROLLUP](sort-group-by-rollup.md)
- [VECTOR GROUP BY / KEY VECTOR USE](vector-group-by.md)

## 행 제한과 분석 함수

- [WINDOW BUFFER](window-buffer.md)
- [COUNT](count.md)
- [COUNT STOPKEY](count-stopkey.md)
- [FIRST ROW](first-row.md)
- [SORT ORDER BY STOPKEY](sort-order-by-stopkey.md)
- [WINDOW SORT](window-sort.md)
- [WINDOW NOSORT](window-nosort.md)
- [WINDOW SORT PUSHED RANK](window-sort-pushed-rank.md)
- [WINDOW NOSORT STOPKEY](window-nosort-stopkey.md)

## 집합 연산과 SQL 변환

- [VIEW PUSHED PREDICATE](view-pushed-predicate.md)
- [FILTER](filter.md)
- [INLIST ITERATOR](inlist-iterator.md)
- [VIEW](view.md)
- [CONCATENATION](concatenation.md)
- [UNION-ALL](union-all.md)
- [UNION (UNION-ALL + UNIQUE)](union.md)
- [INTERSECTION](intersection.md)
- [MINUS](minus.md)
- [TEMP TABLE TRANSFORMATION](temp-table-transformation.md)
- [LOAD AS SELECT (CURSOR DURATION MEMORY)](load-as-select-cursor-duration-memory.md)
- [STATISTICS COLLECTOR](statistics-collector.md)
- [RESULT CACHE](result-cache.md)
- [CONNECT BY](connect-by.md)
- [RECURSIVE WITH PUMP](recursive-with-pump.md)
- [TRANSPOSE](transpose.md)
- [UNPIVOT](unpivot.md)
- [SQL MODEL 계열](model.md)
- [MATCH RECOGNIZE 계열](match-recognize.md)
- [COLLECTION ITERATOR CONSTRUCTOR FETCH](collection-iterator.md)
- [POLYMORPHIC TABLE FUNCTION](polymorphic-table-function.md)

## 파티션과 병렬 실행

- [PARTITION RANGE SINGLE / PARTITION ... SINGLE](partition-single.md)
- [PARTITION RANGE ITERATOR / PARTITION ... ITERATOR](partition-iterator.md)
- [PARTITION RANGE ALL / PARTITION ... ALL](partition-all.md)
- [PARTITION RANGE INLIST / PARTITION ... INLIST](partition-inlist.md)
- [PARTITION RANGE INVALID / PARTITION ... INVALID](partition-invalid.md)
- [PX BLOCK ITERATOR](px-block-iterator.md)
- [PX CHUNK ITERATOR](px-chunk-iterator.md)
- [PX PARTITION RANGE 계열](px-partition.md)
- [PX COORDINATOR](px-coordinator.md)
- [PX RECEIVE](px-receive.md)
- [PX SEND HASH](px-send-hash.md)
- [PX SEND BROADCAST](px-send-broadcast.md)
- [PX SEND RANGE](px-send-range.md)
- [PX SEND ROUND-ROBIN](px-send-round-robin.md)

## 변경과 특수 행 원천

- [SELECT STATEMENT](select-statement.md)
- [FOR UPDATE](for-update.md)
- [UPDATE](update.md)
- [DELETE](delete.md)
- [INSERT / LOAD TABLE CONVENTIONAL](insert.md)
- [LOAD AS SELECT](load-as-select.md)
- [MERGE](merge.md)
- [SEQUENCE](sequence.md)
- [REMOTE](remote.md)
- [TABLE ACCESS IN MEMORY FULL](in-memory-full.md)
- [TABLE ACCESS STORAGE FULL](storage-full.md)

## Materialized View 재작성

- [MAT_VIEW REWRITE ACCESS FULL](mat-view-rewrite-access-full.md)
- [MAT_VIEW REWRITE ACCESS SAMPLE](mat-view-rewrite-access-sample.md)
- [MAT_VIEW REWRITE ACCESS CLUSTER](mat-view-rewrite-access-cluster.md)
- [MAT_VIEW REWRITE ACCESS HASH](mat-view-rewrite-access-hash.md)
- [MAT_VIEW REWRITE ACCESS BY ROWID RANGE](mat-view-rewrite-access-by-rowid-range.md)
- [MAT_VIEW REWRITE ACCESS SAMPLE BY ROWID RANGE](mat-view-rewrite-access-sample-by-rowid-range.md)
- [MAT_VIEW REWRITE ACCESS BY USER ROWID](mat-view-rewrite-access-by-user-rowid.md)
- [MAT_VIEW REWRITE ACCESS BY INDEX ROWID](mat-view-rewrite-access-by-index-rowid.md)
- [MAT_VIEW REWRITE ACCESS BY LOCAL INDEX ROWID](mat-view-rewrite-access-by-local-index-rowid.md)
- [MAT_VIEW REWRITE ACCESS BY GLOBAL INDEX ROWID](mat-view-rewrite-access-by-global-index-rowid.md)

## Oracle OLAP 큐브

- [CUBE JOIN](cube-join.md)
- [CUBE JOIN ANTI](cube-join-anti.md)
- [CUBE JOIN ANTI SNA](cube-join-anti-sna.md)
- [CUBE JOIN OUTER](cube-join-outer.md)
- [CUBE JOIN RIGHT SEMI](cube-join-right-semi.md)
- [CUBE SCAN](cube-scan.md)
- [CUBE SCAN PARTIAL OUTER](cube-scan-partial-outer.md)
- [CUBE SCAN OUTER](cube-scan-outer.md)

## 추가 접근 경로와 변환

- [INDEX STORAGE FAST FULL SCAN](index-storage-fast-full-scan.md)
- [INDEX ... SCAN (IOT의 기본 접근)](index-iot.md)
- [PARTITION RANGE JOIN-FILTER / PART JOIN FILTER CREATE](partition-join-filter.md)
- [PARTITION RANGE SUBQUERY](partition-subquery.md)
- [JSONTABLE EVALUATION](json-table-evaluation.md)
- [XPATH EVALUATION (XMLTABLE)](xmltable-evaluation.md)
- [JOIN FILTER CREATE](join-filter-create.md)
- [JOIN FILTER USE](join-filter-use.md)
- [PX SEND QC (ORDER)](px-send-qc-order.md)
- [PX SEND QC (RANDOM)](px-send-qc-random.md)
- [PX SEND PARTITION (KEY)](px-send-partition-key.md)
- [PX SEND PARTITION (ROWID)](px-send-partition-rowid.md)
- [KEY VECTOR CREATE](key-vector-create.md)
- [KEY VECTOR USE](key-vector-use.md)
