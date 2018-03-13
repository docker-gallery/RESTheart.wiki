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