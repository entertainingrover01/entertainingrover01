# Hi, I'm Krishna Prasad Chapagain

Data Engineer in Chicago, working with Python, SQL, and AWS. I'm finishing an MS in Management Information Systems at UIC (Dec 2026), after 4+ years in data roles at Mu Sigma and WNS.

- Portfolio and writing: [datalytics.work](https://datalytics.work)
- Focus: data pipelines, dbt, lakehouse formats, and cloud data platforms

## Open source contributions

**Merged**

- [dbt-duckdb #964](https://github.com/duckdb/dbt-duckdb/pull/964) — per-catalog capability options for external attachments (issue #951, maintainer-invited): one `capabilities` mapping per attachment or top-level, with catalog-type defaults. Merged Dec 2026.
- [Apache PyIceberg #4471](https://github.com/apache/iceberg-python/pull/4471) — downcasting time64[ns] to time64[us] on write (issue #1169). Merged Nov 2026.

**In review**

- [dbt-duckdb #957](https://github.com/duckdb/dbt-duckdb/pull/957) — CREATE TABLE options hook + `native_partitioned_by` opt-in (CI green)
- [dbt-duckdb #955](https://github.com/duckdb/dbt-duckdb/pull/955) — remote temp staging generalized beyond MotherDuck (CI green)
- [ibis #12239](https://github.com/ibis-project/ibis/pull/12239) — parse fully qualified table names in DuckDB `table()`; [#12246](https://github.com/ibis-project/ibis/pull/12246) — maps with unhashable keys
- [Metaflow #3469](https://github.com/Netflix/metaflow/pull/3469) — preserve '?' in S3 keys; [#3470](https://github.com/Netflix/metaflow/pull/3470) — sort requirement extras for deterministic package keys
- [moto #10636](https://github.com/getmoto/moto/pull/10636) — validate client-provided S3 checksums
- [Narwhals #4192](https://github.com/narwhals-dev/narwhals/pull/4192) — ignore null bounds in PyArrow clip
- [vaex #2504](https://github.com/vaexio/vaex/pull/2504) — pandas-style backreferences in `str.replace` with regex; [#2505](https://github.com/vaexio/vaex/pull/2505) — `astype('str')` on object columns
- [fsspec #2545](https://github.com/fsspec/filesystem_spec/pull/2545) — regression test for ssh URL parsing

## Projects

- [datalytics](https://github.com/entertainingrover01/datalytics) — portfolio site and 30-day data engineering article series ([datalytics.work](https://datalytics.work))
- [dbt-ecommerce-analytics](https://github.com/entertainingrover01/dbt-ecommerce-analytics) — dbt + Databricks medallion lakehouse on 2.35M rows of e-commerce data; 119/119 checks passing, revenue reconciled to the cent
- [aws-governed-nl-to-sql-analytics](https://github.com/entertainingrover01/aws-governed-nl-to-sql-analytics) — governed natural-language-to-SQL analytics on AWS
- [aws-kiro-agentic-database-workflow](https://github.com/entertainingrover01/aws-kiro-agentic-database-workflow) — agentic database workflow built with Kiro
