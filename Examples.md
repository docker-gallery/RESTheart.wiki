# Using API by Example

#### [Create _appdb_ database](Create-appdb-database)
#### [Create _person_ collection on _appdb_ database](create-person-collection-on-appdb-database)
#### [Insert one document on _person_ collection](insert-one-document-on-person-collection)
#### [Update one document on _person_ collection](Update-one-document-on-person-collection)
#### [List all databases](List all databases)




### List collections on _appdb_

#### Request
```
curl -i -X GET \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
 'http://localhost:10080/appdb/'

```
#### Response
```
{
    "_embedded": [
        {
            "_id": "person",
            "_etag": {
                "$oid": "5aa7383a857aba0007504e40"
            },
            "desc": "Persons in my app"
        }
    ],
    "_id": "appdb",
    "_etag": {
        "$oid": "5aa737f7857aba0007504e3f"
    },
    "_size": 1,
    "_total_pages": 1,
    "_returned": 1
}
```




### List documents on _person_ collection

#### Request
```
curl -i -X GET \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
 'http://localhost:10080/appdb/person'
```
#### Response
```
{
    "_embedded": [
        {
            "_id": {
                "$oid": "5aa739ab7ec55efe83deee22"
            },
            "_etag": {
                "$oid": "5aa73a34857aba0007504e46"
            },
            "email": "luizcarlosfaria@gmail.com",
            "name": "Luiz Carlos Faria",
            "pin": "456",
            "roles": [
                "role2",
                "role3"
            ]
        }
    ],
    "_id": "person",
    "_etag": {
        "$oid": "5aa7383a857aba0007504e40"
    },
    "desc": "Persons in my app",
    "_returned": 1
}
```


### Query documents on _person_ collection

#### Request
```
curl -i -X GET \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
 'http://localhost:10080/appdb/person?filter=%7B+'pin'%3A+%22456%22+%7D'
```
#### Response
```
{
    "_embedded": [
        {
            "_id": {
                "$oid": "5aa739ab7ec55efe83deee22"
            },
            "_etag": {
                "$oid": "5aa73a34857aba0007504e46"
            },
            "email": "luizcarlosfaria@gmail.com",
            "name": "Luiz Carlos Faria",
            "pin": "456",
            "roles": [
                "role2",
                "role3"
            ]
        }
    ],
    "_id": "person",
    "_etag": {
        "$oid": "5aa7383a857aba0007504e40"
    },
    "desc": "Persons in my app",
    "_returned": 1
}
```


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

