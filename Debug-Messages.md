#JSQueue - Debug Messages
JSQueue supports sending out debug messages in various different states and saying where it came from.

You can send out a debug message as follows:
```JavaScript
jsqueue.add(
    {
        'component': 'DEBUG',
        'command': 'DEBUG_MSG',
        'data': {
            //What the debug message is relevant to
            'caller': 'onload',
            //The debug message
            'msg': 'This is a debug message',
            /*
            The state of the debug message. Accepted states:
                - info
                - warn
                - error
            */
            'state': 'info'  
        }
    });
```