#JSQueue - Event Handling
You can easily handle events in JSQueue that will enable you to listen for various actions such as when something is clicked and schedule other JSQueue actions to happen when the event is triggered.

Related Functions:
- [Adding Events](#adding-events)
- [Chaining Events](#chaining-events)

##Adding Events
To add an event to JSQueue, you can simply use the code as follows:
````JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_ADD_EVENTS',
        'data': {
            "triggers": [                                    
                {
                    //The class you want to add the event trigger to.
                    "aclass": "#config-delete",
                    //The type of trigger, in this example it's whenever the element is clicked.
                    "atrigger": "click",
                    //The function to run when the event is triggered.
                    "afunction": function() {
                        jsqueue.add(
                            {
                                'component': 'TOOLS',
                                'command': 'TOOLS_DISABLE_BUTTON',
                                'data': {
                                    'button': '#config-delete',
                                    'text': 'Deleting...  ',
                                    'displayLoadAnimation': true
                                }
                             });
                     }
                 }
    });
````
As you can see in this example, I've created a event listener that will fire the function *afunction* whenever the *#config-delete* element is clicked on. In this instance, what this will do is change the button's text to *"Deleting..."* and display the loading spinner.

##Chaining Events
JSQueue supports chaining events, so you can create triggers for multiple events in one *TOOLS_ADD_EVENTS* call. You do this by adding more events into the triggers array. An example of this is as follows:
````JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_ADD_EVENTS',
        'data': {
            "triggers": [                                    
                {
                    //The class you want to add the event trigger to.
                    "aclass": "#config-delete",
                    //The type of trigger, in this example it's whenever the element is clicked.
                    "atrigger": "click",
                    //The function to run when the event is triggered.
                    "afunction": function() {
                        jsqueue.add(
                            {
                                'component': 'TOOLS',
                                'command': 'TOOLS_DISABLE_BUTTON',
                                'data': {
                                    'button': '#config-delete',
                                    'text': 'Deleting...  ',
                                    'displayLoadAnimation': true
                                }
                             });
                     }
                 },
                 {
                     //The class that you want to add the event listener to.
                     "aclass": "#config-save",
                     //The type of trigger
                     "atrigger": "click",
                     //The function to run when the event is triggered.
                     "afunction": function () {
                          jsqueue.add(
                            {
                                'component': 'TOOLS',
                                'command': 'TOOLS_DISABLE_BUTTON',
                                'data': {
                                    'button': '#config-save',
                                    'text': 'Saving...  ',
                                    'displayLoadAnimation': true
                                }
                             });
                     }                     
                 }
    });
````
This example adds two event listeners, one that will listen for when the *#config-delete* button is clicked on, and one for when the *#config-save* button is clicked on.