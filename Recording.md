## Start a new recording

If there is a previously recorded test in the workspace, clear it by clicking the trash icon ![Trach icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/trashIcon.png).  
Start a new recording by clicking the Video Recorder icon ![Record icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/recordIcon.png).  
Then enter the url you want to start recording from into the prompt popup.  
![Url Prompt](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/urlPrompt.png)  
The record icon should turn red, ![Red Record](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/redRecord.png) and the browser should navigate to your URL. **This action will take over the current active tab of the browser.** Focus has already been given to your web app. You are now ready to start recording user actions in your web app.

## Resume/Append to a recording.

If there is already a recording in the workspace it is possible to record over any tail of it. Set the current step to the one you want to record over.  
Click record icon ![Record icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/recordIcon.png). **This step and all past this point will be deleted!**  
The record icon should turn red ![Red Record](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/redRecord.png).  
The browser will **not** navigate. **This action will take over the current active tab of the browser.** Focus has already been given to your web app. You are now ready to start recording user actions in your web app. All user actions recorded will be appended to the just truncated test.  

## Recording User Actions

You can start using your application 'normally' via mouse or keyboard actions. As you interact with the your application, Brimstone will change the mouse cursor to various states to convey information to you. For example, when you move the mouse, the mouse cursor will change to ![mousemove](https://github.com/zacfilan/brimstone-recorder/blob/master/images/mouse.png). You shouldn't start a *different* user action (e.g. click the mouse) until:

1. the mouse cursor returns to normal
2. the expected screen (right card) in the brimstone workspace looks correct to you

Step 1 above insures that Brimstone knows that you are done with inputing the current action type, and starts sampling the application screen.
Step 2 above insures that you have determined that the app really is done with that action. e.g. For a mouseove hover action, effects like popups have occurred. 

## Understanding the recorder

User actions are recorded, in a way that might be counter-intuitive but understanding the mechanism can help you record successfully. A user action is recorded with the required **starting** screenshot to perform that action. It is NOT recorded with the screen state when the action completes. For example, consider a mousemove action that you want to perform from the current state to a button. 

| You | Brimstone |
| --- | --------- |
| Look at the screen and say to yourself "yup that looks right, I will start my mousemove", and you start moving the mouse. | Will record that **starting** screenshot and action as this mouse move action, and change the mouse cursor |
| Stop moving the mouse when it is over the button. | Reverts the mouse cursor to normal, and starts sampling the actual screen and updates the 2nd card in the workspace periodically | 
| Wait for the hover of the mouse over the button to trigger the button styles to change. | Keeps on sampling the screen |

This pattern is then repeated for the next action, e.g. a mouse click.

### mousemove

When you start moving the mouse brimstone snapshots the screen to know the starting state of your mousemove. The mouse cursor will be changed to ![mouse](https://github.com/zacfilan/brimstone-recorder/blob/master/images/mouse.png). Once you stop moving the mouse for an option configurable amount of time (default 500ms), the mouse cursor will return to normal, and your mousemove will be recorded. as a typing action. Most of the time it suffices to type at a normal speed. However, if you want to record the screen state after each keystroke (e.g. to verify a list is filtered/populated correctly every time you press a key) then just type slow enough to see the recorded state in the workspace after each key.
### key sequence

When you start typing Brimstone will queue the keypresses, and change the mouse cursor to a keyboard ![keyboard](https://github.com/zacfilan/brimstone-recorder/blob/master/images/keyboard.png). Once you stop typing for a option configurable amount of time (default 500ms), the mouse cursor will return to normal and your sequence of keys will be recorded as a typing action. Most of the time it suffices to type at a normal speed. However, if you want to record the screen state after each keystroke (e.g. to verify a list is filtered/populated correctly every time you press a key) then just type slow enough to see the recorded state in the workspace after each key.

### mouse left click

Single clicks are recorded atomically.

### mouse right click

Right clicks are recorded atomically.

### mouse left double click

Mouse left double clicks are recorded atomically.

### mouse wheel scroll



### select change events

This one is a bit technical, and deals with the fact that user actions you perform inside the "shadow DOM" are not directly recordable. e.g. Common HTML dropdown options are in the shadow DOM. If you don't know what the shadow DOM is, don't worry you should be able to ignore it, and Brimstone should "just work". When the actual value is selected in the shadow DOM, the value of the element will change and Brimstone will be able to record it this change.

### Dos and Don'ts.

* Don't use a password manager or chrome autofill to auto populate fields, this is invisible to the recorder.   
* Do watch the workspace to see what Brimstone recorded for each user action.  
    Just before you record an action, you are tacitly saything that the curent screen is in the correct state after executing the _previous_ action. Only you know if your app is truely working _correctly_. Brimstone can only tell you when it is working _differently_.  
* Do use the mouse scroll wheel for scrolling. Do use it slower than normal.  
* Do always end your recording by pressing the 'End Recording' button.  
* Do save and organize your recordings.  
* Don't move the mouse unless the screen is actually ready for your next user action.  
    Outside of Brimstone, I am in the habit of wiggling the mouse around while I wait for the next screen in the browser to render. I am easily bored. *Don't do this when recording in Brimstone.* Brimstone uses your movement of the mouse as an indication that the screen **is** ready for your next user action.  

## Stop a recording
Stop a recording by clicking the Video Recorder icon ![Red Record](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/redRecord.png) again, and it should revert to its inactive state ![Record icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/recordIcon.png). This will capture the final expected state for the last user action recorded.

## FAQ
1. How do I record scrolling?  
    As of 7/21/2021 only mouse wheel scrolling is recorded. Specfically, moving scrollbars with mousedown, mousemove, mouseup will not be interpreted as a scroll user input.  
2. Why can't I record a maximized tab?  
    Brimstone uses the [chrome.debugger](https://developer.chrome.com/docs/extensions/reference/debugger/) API, which injects a banner into the browser. You need to leave some space for it.  


