#JSQueue - Progress Bars
You can easily create and update a progress bar in JSQueue. This will be handy for when you've got a big task to do that would take a while and a simple loading spinner isn't enough.

Related Functions:
- [Creating a Progress Bar](#adding-events)
- [Updating a Progress Bar](#chaining-events)

##Creating a Progress Bar
To create a progress bar, use the following code:
```JavaScript
jsqueue.add(
{
    'component': 'TOOLS',
    'command': 'TOOLS_PROGRESS_DISPLAY',
    'data': {
        //The element where you want to insert the progress bar - it will override everything inside.
        'element': '#progress-div'
        //The name you want to associate with the progress bar.
        'name': 'progress-of-render'
    }
});
```
This will create a progress bar with the value of 0%, indicating that something is about to happen.

##Updating a Progress Bar
In order to update a progress bar, use the following code:
```JavaScript
jsqueue.add(
{
    'component: 'TOOLS',
    'command: 'TOOLS_PROGRESS_UPDATE',
    'data': {
        //The name of the progress bar that you defined when you created the progress bar.
        'element': '#progress-of-render',
        //How far the progress bar has progressed.
        'progress': '75%'
    }
});
```
This will change the progress of the _#progress-of-render_ progress bar to 75%.
