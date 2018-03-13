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