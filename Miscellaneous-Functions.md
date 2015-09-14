#JSQueue Tools - Miscellaneous Functions

There are other miscellaneous functions within JSQueue tools that you may find useful. These include:
- [Delaying Actions](#delaying-actions)
- [Displaying Load Animations](#displaying-load-animations)
- [Changing Element Values](#changing-an-element-value)
- [Hiding Elements](#hiding-elements)
- [Running JavaScript Functions](#running-javascript-functions)

##Delaying Actions
You can schedule a JSQueue action to run at a later date with *TOOLS_DELAY_ACTION*. You can use this as follows:

```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_DELAY_ACTION',
        'data': {
            //The JSQueue command to run after the delay.
            'component': 'TOOLS',
            'command': 'TOOLS_CHANGE_BUTTON_TEXT',
            'data': {
                'button': '#config-save',
                'text': 'Save'
            },
            //The delay in milliseconds
            'delay': '5000'
        }
    }
});
```

This will schedule the button of *#config-save* to change the text to *Save* (As shown [here](https://github.com/nautoguide/jsqueue/wiki/Manipulating-Buttons)) after 5 seconds. You can schedule any JSQueue action like you would elsewhere, like chaining methods:
```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_DELAY_ACTION',
        'data': {
            //The JSQueue command to run after the delay.
            'component': 'TOOLS',
            'command': 'TOOLS_CHANGE_BUTTON_TEXT',
            'data': {
                'button': '#config-save',
                'text': 'Save'
            },
            'chain': [
                {
                    'component': 'TOOLS',
                    'command': 'TOOLS_DISABLE_BUTTON',
                    'data': {
                        'button': '#config-save'
                    }
                }
            ]
            //The delay in milliseconds
            'delay': '5000'
        }
    }
});
```

##Displaying Load Animations
As you may have seen in [manipulating buttons](https://github.com/nautoguide/jsqueue/wiki/Manipulating-Buttons), JSQueue supports displaying load animations to signify that a process is happening. This isn't just restricted to just buttons though, it can be applied to any element with *TOOLS_DISPLAY_LOAD_ANIMATION*.

You can use it as follows:
```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_DISPLAY_LOAD_ANIMATION',
        'data': {
            //The element to display the load animation on.
            'element': '#config-save'
        }
    }
});
```
This will append `<span class='glyphicon glyphicon-refresh spinning'></span>` to the element provided, so if you had a button with the syntax of
```XML
<button id="config-save">
Save Changes
</button>
```
and called the display load animation command it will become
```XML
<button id="config-save">
Save Changes
<span class='glyphicon glyphicon-refresh spinning'></span>
</button>
```

##Changing an Element Value
You can change the value of an element in JSQueue as follows:
```JavaScript
jsqueue.add(
    {
        {
            'component': 'TOOLS',
            'command': 'TOOLS_UPDATE_VALUE',
            'data': {
                //The element that you want to change the value of
                'element': '#site-header',
                //What you want to set the value of the element to
                'value': 'JSQueue'
            }
        }
    });
```
What this will do is it will change the value of the *#site-header* element to be *JSQueue*

##Hiding Elements
You can hide elements in JSQueue with the following code:
```JavaScript
jsqueue.add(
    {
        {
            'component': 'TOOLS',
            'command': 'TOOLS_TOGGLE_HIDDEN',
            'data': {
                //All of the elements that you want to hide.
                'elements': [
                    '#site-description'
                ]
        }
    });
```
What this will do is it will hide the *site-description* element until it's been told to unhide otherwise. If you want to hide multiple elements at the same time you can add more elements to the array:
```JavaScript
jsqueue.add(
    {
        {
            'component': 'TOOLS',
            'command': 'TOOLS_TOGGLE_HIDDEN',
            'data': {
                //All of the elements that you want to hide.
                'elements': [
                    '#site-description',
                    '#site-title'
                ]
        }
    });
```
This will hide both the *site-description* and the *site-title* elements.

##Running JavaScript Functions
At some point you may need to run a standard JavaScript function, which you can do with *TOOLS_RUN_FUNCTION*. You can use it as follows:
```JavaScript
jsqueue.add(
    {
        'component': 'TOOLS',
        'command': 'TOOLS_RUN_FUNCTION',
        'data': {
            //The function that you want to run.
            'afunction': 'updatePage'
        }
    });
```
This will call the *updatePage* function when this command in the queue is called.