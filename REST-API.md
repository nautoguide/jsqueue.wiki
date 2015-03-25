#JSQueue - REST API
JSQueue supports asynchronously sending and receiving data through a REST API. This is handled through the *TOOLS_REST_API* command.

REST API Methods:
- [Sending and Receiving Data](#sending-and-receiving-data)
- [Form Validation](#form-validation)

##Sending and Receiving Data
You can use the REST API functionality within JSQueue as follows:
```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_REST_API',
        'data': {
            //The location of the REST API service that you're using. 
            'uri': '{$uri}{$schema}/_portal/',
             //The data you want to send to the REST API.
            'json': {
                //The API that you're interfacing with.
                "api": "configuration_api",
                //The call you wish to do to that API
                "action": "list_user_types"
             }
        }
    }
```

What this will do will call the *configuration_api* to list all of the user types and insert it into the datastack where other functions can make use of it, for example displaying a template to list all of the user types on a page.

If you need to send more information to the REST API, you can do so with a payload:
```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_REST_API',
        'data': {
            //The location of the REST API service that you're using. 
            'uri': '{$uri}{$schema}/{$app}/',
            //The data you want to send to the REST API.
            'json': {
                //The API that you're interfacing with.
                "api": "configuration_api",
                //The call you wish to do to that API
                "action": "get_client_resource",
                //The payload that you wish to send alongside that API call for any parameters.
                "payload": {
                    "resource_name": ["{$smarty.request.config}"],
                    "customer_specific": "true"
                }
            }
        }
    }
```
What this will do is get the information about a specific client resource as defined in the get parameter for config (`?config=test`) and for it to be customer specific. It will then insert it into the datastack like before so other functions can make use of it.

##Form Validation
JSQueue supports validating a form before sending it to the REST API server. You can use it as follows:

```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_REST_API',
        'data': {
            //The location of the REST API service that you're using. 
            'uri': '{$uri}{$schema}/_portal/',
            //The form element that you wish to validate.
            'form': '#user_type_create_form',
            //The validate function to check if the form is valid or not.
            'validatefunction': 'validateForm',
            //The data you want to send to the REST API.
            'json': {
                //The API that you're interfacing with.
                "api": "configuration_api",
                //The call you wish to do to that API
                "action": "add_user_type",
                //The payload that you wish to send alongside that API call for any parameters.
                "payload": {
                    "_user_type_name": $("#user_type_name").val(),
                    "user_type_id": $("#user_type_id").val(),
                    "user_level": $("#user_type_level").val()
                }
             }
         }
     });
```
This will call the defined validate function on the page when the REST API call is submitted, if the validate function returns false, the data won't be sent to the REST API server.