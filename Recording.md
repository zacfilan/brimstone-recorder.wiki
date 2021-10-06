# Launch the workspace.

Go to the website you want to record. Poke the ![Brimstone Icon](https://github.com/zacfilan/brimstone-recorder/blob/master/images/grey_b_32.png) icon to launch the workspace. 

## Start a recording
Start a recording by clicking the Video Recorder icon <img src="https://github.com/zacfilan/brimstone-recorder/blob/master/images/font-awesome/video-solid.svg" alt="alt text" width="32" height="32">. Then enter the url you want to start recording from into the prompt popup.

## Stop a recording
Stop a recording by clicking the Video Recorder icon <img src="https://github.com/zacfilan/brimstone-recorder/blob/master/images/font-awesome/video-solid.svg" alt="alt text" width="32" height="32"> again.

## Resume/Append to a recording.
Set the current step to the one you want to record over. When you click the Video Recorder icon <img src="https://github.com/zacfilan/brimstone-recorder/blob/master/images/font-awesome/video-solid.svg" alt="alt text" width="32" height="32"> this step and all past this point will be deleted, then 
 your subsequent recorded steps will be appended.
## Dos and Don'ts.

* Don't use a password manager or chrome autofill to auto populate fields, this is invisible to the recorder.
 
* Do watch the workspace to see what Brimstone recorded for each user action.

    Just before you record an action, you are tacitly saything that the curent screen is in the correct state after executing the _previous_ action. Only you know if your app is truely working _correctly_. Brimstone can only tell you when it is working _differently_. 

* Do use the mouse scroll wheel for scrolling. Do use it slower than normal.

* Do always end your recording by pressing the 'End Recording' button.

* Do save and organize your recordings.

* Don't move the mouse unless the screen is actually ready for your next user action.

    Outside of Brimstone, I am in the habit of wiggling the mouse around while I wait for the next screen in the browser to render. I am easily bored. *Don't do this when recording in Brimstone.* Brimstone uses your movement of the mouse as an indication that the screen **is** ready for your next user action. 

# Configuration

Certain aspects of recording an be controlled by user configuration.

## Keypresses

Keypresses are queued and recorded when the user has stopped typing for a configurable amount of time (500ms). Most of the time it suffices to type at a normal speed. However, if you want to record the screen state after each keystoroke (for example to verify a list is filtered/populated correctly every time the user presses a key) just type slow enough to see the recorded state in the workspace after each key.

## FAQ
1. How do I record scrolling?

    As of 7/21/2021 only mouse wheel scrolling is recorded. Specfically, moving scrollbars with mousedown, mousemove, mouseup will not be interpreted as a scroll user input.

2. Why can't I record a maximized tab?

    Brimstone uses the [chrome.debugger](https://developer.chrome.com/docs/extensions/reference/debugger/) API, which injects a banner into the browser. You need to leave some space for it.


