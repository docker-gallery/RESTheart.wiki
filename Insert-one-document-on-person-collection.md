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