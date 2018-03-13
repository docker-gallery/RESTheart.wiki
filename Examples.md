# Using API by Example

#### [Create _appdb_ database](Create-appdb-database)
#### [Create _person_ collection on _appdb_ database](Create-person-collection-on-appdb-database)
#### [Insert one document on _person_ collection](Insert-one-document-on-person-collection)
#### [Update one document on _person_ collection](Update-one-document-on-person-collection)
#### [List all databases](List-all-databases)
#### [List collections on _appdb_](List-collections-on-appdb)
#### [List documents on _person_ collection](List-documents-on-person-collection)
#### [Query documents on _person_ collection](Query-documents-on-person-collection)






### Delete document on _person_ collection

#### Request
```
curl -i -X DELETE \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
 'http://localhost:10080/appdb/person/5aa739ab7ec55efe83deee22'
```
#### Response
```
204 - No Content
```









### Drop _person_ collection

#### Request
```
curl -i -X DELETE \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
   -H "If-Match:5aa7383a857aba0007504e40" \
 'http://localhost:10080/appdb/person/'
```
#### Response
```
204 - No Content
```










### Drop _appdb_ database

#### Request
```
curl -i -X DELETE \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
   -H "If-Match:5aa737f7857aba0007504e3f" \
 'http://localhost:10080/appdb/'
```
#### Response
```
204 - No Content
```

