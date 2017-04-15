The following tables show the support for each of the REST verb/uri combinations supported by AvanceDB. If a combination isn't listed then it probably isn't supported yet.

## Server

URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/  | HEAD | **Yes**
/  | GET | **Yes**
/_active_tasks | GET | No | | | Returns a stub response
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

## Database

URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/   | HEAD | **Yes**
    | GET  | **Yes**
    | PUT  | **Yes**
    | DELETE | **Yes**
    | POST | **Yes**
/_all_docs | GET | **Partial** | conflicts | No | Ignored
           |     |         | descending | **Yes**
           |     |         | endkey | **Yes**
           |     |         | end_key | **Yes**
           |     |         | endkey_docid | **Yes**
           |     |         | end_key_doc_id | **Yes**
           |     |         | include_docs | **Yes**
           |     |         | inclusive_end | **Yes**
           |     |         | key | **Yes**
           |     |         | limit | **Yes**
           |     |         | skip | **Yes**
           |     |         | stale | no | Ignored
           |     |         | startkey | **Yes**
           |     |         | start_key | **Yes**
           |     |         | startkey_docid | **Yes**
           |     |         | start_key_doc_id | **Yes**
           |     |         | update_seq | **Yes**
/_all_docs | POST | **Partial** | conflicts | No | Ignored
           |      |         | descending | **Yes**
           |      |         | include_docs | **Yes**
           |      |         | limit | **Yes**
           |      |         | skip | **Yes**
           |      |         | stale | no | Ignored
           |      |         | update_seq | **Yes**
/_bulk_docs | POST | **Partial** | new_edits | **Yes**
            |      |             | all_or_nothing | No
/_changes | * | No
/_compact | * | No
/_compact/design-doc | * | No
/_ensure_full_commit | POST | **Yes**
/_view_cleanup | * | No
/_security | * | No
/_temp_view | POST | **Partial** | conflicts | No | Ignored
            |      |             | descending | **Yes**
            |      |             | endkey | **Yes**
            |      |             | end_key | **Yes**
            |      |             | endkey_docid | **Yes**
            |      |             | end_key_doc_id | **Yes**
            |      |             | include_docs | **Yes**
            |      |             | inclusive_end | **Yes**
            |      |             | key | **Yes**
            |      |             | limit | **Yes**
            |      |             | skip | **Yes**
            |      |             | stale | no | Ignored
            |      |             | startkey | **Yes**
            |      |             | start_key | **Yes**
            |      |             | startkey_docid | **Yes**
            |      |             | start_key_doc_id | **Yes**
            |      |             | update_seq | no
            |      |             | group | no | To be added
            |      |             | group_level | no | To be added
            |      |             | reduce | no | To be added
/_purge | * | No
/_missing_revs | * | No
/_revs_diff | POST | **Yes**
/_revs_limit | GET | **Yes**     | | | Always returns 1
/_revs_limit | PUT | No
/_local/id | GET | **Partial** | * | No
           | PUT | **Partial** | * | No
           | DELETE | **Partial** | * | No
           | COPY | No | * | No

## Documents

URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/db/doc | HEAD | **Yes**
        | GET | **Yes**
        | PUT | **Partial** | batch | No
        | DELETE | **Partial** | rev | **Yes**
        |        |             | batch | No
        | COPY   | No

## Designs

URI|Verb|Support|Param|Support|Notes
---|----|-------|-----|-------|-----
/db/design | HEAD | **Yes**
           | GET | **Yes**
           | PUT | **Partial** | batch | No
           | DELETE | **Yes** | rev | **Yes**
           | COPY   | No