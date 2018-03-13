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
