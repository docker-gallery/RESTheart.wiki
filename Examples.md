# Using API by Example

### Create _appdb_ database
#### Request
```
curl -i -X PUT \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
   -H "Content-Type:application/json" \
   -d \
'{
  "desc" :"Application Database"
}' \
 'http://localhost:10080/appdb'
```
#### Response
```
201 - Created
```








### Create _person_ collection on _appdb_ database
#### Request
```
curl -i -X PUT \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
   -H "Content-Type:application/json" \
   -d \
'{
  "desc" :"Persons in my app"
}' \
 'http://localhost:10080/appdb/person'
```
#### Response
```
201 - Created
```







### Insert one document on _person_ collection
#### Request
```
curl -i -X POST \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
   -H "Content-Type:application/json" \
   -d \
'{      
  "name": "Luiz Carlos Faria"
  "email": "luizcarlosfaria@gmail.com", 
  "pin": "123",
  "roles": [ "role1" ]
}' \
 'http://localhost:10080/appdb/person'
```
#### Response
```
201 - Created
```


### Update one document on _person_ collection
#### Request
```
curl -i -X PUT \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
   -H "Content-Type:application/json" \
   -d \
'{      
  "name": "Luiz Carlos Faria"
  "email": "luizcarlosfaria@gmail.com", 
  "pin": "456",
  "roles": [ "role2", "role3" ]
}' \
 'http://localhost:10080/appdb/person/5aa739ab7ec55efe83deee22'
```
#### Response
```
200 - Ok
```



### List all databases

#### Request
```
curl -i -X GET \
   -H "Authorization:Basic YWRtaW46YWRtaW4=" \
 'http://localhost:10080/'

```
#### Response
```
{
    "_embedded": [
        {
            "_id": "appdb",
            "_etag": {
                "$oid": "5aa737f7857aba0007504e3f"
            }
        }
    ],
    "_size": 1,
    "_total_pages": 1,
    "_returned": 1
}
```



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

