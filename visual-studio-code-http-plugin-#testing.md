
The following environment variables are required in your VS code settings file ($HOME/Library/Application\ Support/Code/User/settings.json)

    "rest-client.environmentVariables": {
        "$shared": {
        },
        "local": {	    
            "identity_host": "https://api-ppe.tesco.com",
            "identity_client_id": "",
            "identity_username":"",
            "identity_password":"",

	    "coupons_host": "http://localhost:4002/coupons"        
        },
        "ppe": {
            "identity_host": "https://api-ppe.tesco.com",
            "identity_client_id": "",
            "identity_username":"",
            "identity_password":"",

	    "coupons_host": "https://api-ppe.tesco.com/storedvalue/coupons"    
        }
    }