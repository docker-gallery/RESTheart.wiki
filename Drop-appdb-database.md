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