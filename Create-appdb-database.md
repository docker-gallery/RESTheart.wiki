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