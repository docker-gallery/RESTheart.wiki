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