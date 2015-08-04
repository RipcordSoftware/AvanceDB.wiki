The following tables show the support for each of the REST verb/uri combinations supported by AvanceDB. If a combination isn't listed then it probably isn't supported yet.

##Server
URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/  | GET | **Yes**
/_active_tasks | GET | No
/_all_dbs | GET | **Yes**
/_config | GET | **Partial** | | | `query_servers` and `native_query_servers` only
/_db_updates | GET | No
/_log | GET | No
/_replicate | POST | No
/_restart | POST | No
/_stats | GET | No
/_utils | * | **Yes**
/_uuids | GET | **Yes** | count | **Yes**
/favicon | GET | No

##Database
URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/db | HEAD | **Yes**
    | GET  | **Yes**
    | PUT  | **Yes**
    | DELETE | **Yes**
    | POST | No
/db/_all_docs | GET | Partial | conflicts | No | Ignored
              |     |         | descending | **Yes**
              |     |         | endkey | **Yes**
              |     |         | end_key | **Yes**
              |     |         | endkey_docid | **Yes**
              |     |         | end_key_doc_id | **Yes**
              |     |         | include_docs | **Yes**
              |     |         | inclusive_end | **Yes**
              |     |         | key | no | Will be added
              |     |         | limit | **Yes**
              |     |         | skip | **Yes**
              |     |         | stale | no | Ignored
              |     |         | startkey | **Yes**
              |     |         | start_key | **Yes**
              |     |         | startkey_docid | **Yes**
              |     |         | start_key_doc_id | **Yes**
              |     |         | update_seq | no | Will be added
/db/_all_docs | POST | No
/db/_bulk_docs | POST | No
/db/_changes | * | No
/db/_compact | * | No
/db/_compact/design-doc | * | No
/db/_ensure_full_commit | * | No
/db/_view_cleanup | * | No
/db/_security | * | No
/db/_temp_view | * | No
/db/_purge | * | No
/db/_missing_revs | * | No
/db/_revs_diff | * | No
/db/_revs_limit | * | No
/db/_local/id | * | No

##Documents
URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/db/doc | HEAD | **Yes**
        | GET | **Partial** | * | No
        | PUT | **Partial** | batch | No
        | DELETE | **Partial** | rev | **Yes**
        |        |             | batch | No
        | COPY   | No