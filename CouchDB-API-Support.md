The following table shows the support for each of the REST verb/uri combinations supported by AvanceDB. If a combination isn't listed then it probably isn't supported yet.

##Server
URI|Verb|Supported|Params.|Supported|Notes
---|----|---------|-------|---------|-----
/  | GET | **Yes**
/_active_tasks | GET | No
/_all_dbs | GET | **Yes**
/_config | GET | **Partial** | | | query_servers and native_query_servers only
/_db_updates | GET | No
/_log | GET | No
/_replicate | POST | No
/_restart | POST | No
/_stats | GET | No
/_utils | * | **Yes**
/_uuids | GET | **Yes** | count | **Yes**
/favicon | GET | No

##Database
URI|Verb|Supported|Params.|Supported|Notes
---|----|---------|-------|---------|-----
/db | HEAD | **Yes**
    | GET  | **Yes**
    | PUT  | **Yes**
    | DELETE | **Yes**
    | POST | No