# JSQueue - Manipulating Buttons

You can easily manipulate buttons to ease your workflow with JSQueue. Currently the functions include:
- [Enabling Buttons](#enabling-buttons)
- [Disabling Buttons](#disabling-buttons)
- [Changing Button Text](#changing-button-text)
- [Changing Button Colour](#changing-button-colour)

## Enabling Buttons

To enable a button in JSQueue, simply use the following:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_ENABLE_BUTTON',
            'data': {
                //The button that you want to enable.
                'button': '#config-save'
            }        
        });
````
You can enable multiple buttons in one call with the following code:
```JavaScript
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_ENABLE_BUTTON',
            'data': {
                //The buttons that you want to enable.
                'buttons': ["#button1", "#button2", "#button3"]
            }        
        });
```
You can optionally pass in a text field into the data array if you wanted to change the button text at the same time, this would be done as follows:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_ENABLE_BUTTON',
            'data': {
                //The button that you want to enable.
                'button': '#config-save',
                //The text that you want to set to the button.
                'text': 'Saved.'
            }        
        });
````
If you previously disabled the button, you can revert the text back to what it was before. The previous text is saved as an attribute to the button when you disable it, and you can retrieve it as follows:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_ENABLE_BUTTON',
            'data': {
                //The button that you want to enable.
                'button': '#config-save',
                //If you want to revert the text back to what it was before.
                'revert': true
            }        
        });
````
You can optionally change the class of the button as follows:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_ENABLE_BUTTON',
            'data': {
                //The button that you want to enable.
                'button': '#config-save',
                //If you want to revert the text to what it was before.
                'revert': true,
                //The class you want to set the button to.
                'aclass': 'btn-danger'
            }        
        });
````
## Disabling Buttons

To disable a button in JSQueue, simply use the following:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_DISABLE_BUTTON',
            'data': {
                //The button that you want to disable.
                'button': '#config-save'
            }        
        });
````
You can disable multiple buttons in one call with the following code:
```JavaScript
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_DISABLE_BUTTON',
            'data': {
                //The buttons that you want to disable.
                'buttons': ["#button1", "#button2", "#button3"]
            }        
        });
```
You can optionally pass in a text field into the data array if you wanted to change the button text at the same time, this would be done as follows:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_DISABLE_BUTTON',
            'data': {
                //The button that you want to disable.
                'button': '#config-save',
                //The text that you want to set to the button.
                'text': 'Saved.'
            }        
        });
````
You can optionally display a loading spinner when you disable a button. This is useful for example to signify that a process is happening.
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_DISABLE_BUTTON',
            'data': {
                //The button that you want to disable.
                'button': '#config-save',
                //The text that you want to set to the button.
                'text': 'Saved.',
                //Whether you want to display a load animation or not.
                'displayLoadAnimation': true
            }        
        });
````
You can optionally change the class of the button as follows:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_DISABLE_BUTTON',
            'data': {
                //The button that you want to disable.
                'button': '#config-save',
                //The text that you want to set to the button.
                'text': 'Saved.',
                //The class that you want to set to the button.
                'aclass': 'btn-danger'
            }        
        });
````

## Changing Button Text
Whilst you can change the text of a button with the above methods, you can also choose to only change the button text, without needing to disable or enable the button. You can do this with the following:
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_CHANGE_BUTTON_TEXT',
            'data': {
                //The button that you want to change the text of.
                'button': '#config-save',
                //The text that you want to set to the button.
                'text': 'Saved.',
            }        
        });
````

## Changing Button Colour
You can change the colour of the button by using the following method which will change the class of the button.
````JavaScript    
jsqueue.add(
        {
            'component': 'TOOLS',
            'command': 'TOOLS_CHANGE_BUTTON_COLOUR',
            'data': {
                //The button that you want to change the colour of.
                'button': '#config-delete'
                //The class you want to assign to the button.
                'toAdd': 'btn-primary',
                //The current class that you want to remove from the button.
                'toRemove': 'btn-danger'
            }        
        });
````
This will remove the *btn-danger* class from *#config-delete* and it will add the *btn-primary* class to it.
