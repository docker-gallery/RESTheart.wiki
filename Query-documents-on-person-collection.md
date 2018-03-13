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
