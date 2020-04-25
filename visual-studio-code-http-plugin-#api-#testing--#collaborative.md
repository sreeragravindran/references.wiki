
The environment variables can be configured in your VS code settings file: ($HOME/Library/Application\ Support/Code/User/settings.json)

```
    "rest-client.environmentVariables": {
        "$shared": {
        },
        "local": {	    
            "host": "https://api.com",
            "client_id": "",
            "username":"",
            "password":""  
        },
        "ppe": {
            "host": "https://api-ppe.com",
            "client_id": "",
            "username":"",
            "password":""
        }
    }
```
### references 

[https://marketplace.visualstudio.com/items?itemName=humao.rest-client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)

[https://dev.to/techwatching/testing-your-api-with-rest-client-h23](https://dev.to/techwatching/testing-your-api-with-rest-client-h23)