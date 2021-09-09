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

* Do type slower than normal.

    Brimstone is executing code, including taking a screenshot, for each key you press. If you perform too many user input actions too fast, some events may be missed. For example some searches and filters update a chunk of the screen each time you press a key. Be aware of that, slow down and look at the screen for a moment between each keypress. 
    
* Do watch the workspace to see what Brimstone recorded for each user action.

    Just before you record an action, you are tacitly saything that the curent screen is in the correct state after executing the _previous_ action. Only you know if your app is truely working _correctly_. Brimstone can only tell you when it is working _differently_. 

* Do use the mouse scroll wheel for scrolling. Do use it slower than normal.

* Do always end your recording by pressing the 'End Recording' button.

* Do save and organize your recordings.

* Don't move the mouse unless the screen is actually ready for your next user action.

    Outside of Brimstone, I am in the habit of wiggling the mouse around while I wait for the next screen in the browser to render. I am easily bored. *Don't do this when recording in Brimstone.* Brimstone uses your movement of the mouse as an indication that the screen **is** ready for your next user action. 

## Workarounds

* Brimstone cannot record inside of shadow dom components. Here are some possible workarounds.
* For the \<select\> element dropdown: Rather than open the dropdown and scroll, get focus to the element via tab, click or doubleclick, then try a keypress directly on the select. e.g. If your choice starts with o, type o. This will cycle through the choices starting with o. Arrow keys also work. Experiment. 

# Configuration

Certain aspects of recording an be controlled by user configuration.

## Keypresses

Recording keypresses can operate in two modes. The first is strict mode. In strict mode, every keypress is considered an individual user action and generates its own step and screenshot in the recording. The advantage of this mode is enhanced verification. e.g. Some search inputs offer new suggestions for each key typed. This mode will check these. The disadvatage is it is generally slower.

The second is loose mode. In loose mode the keypresses that occur *on the same input* are bundled until a terminating user action is detected. This mode, generates one user action (and screenshot) in the recording for potentially many actual user actions that were performed during recording. The advantages of this mode include less steps recorded which translates directly to improved recording speed, playback speed, and smaller recording filesize. The disadvantage is reduced verification. 

## FAQ
1. How do I record scrolling?

    As of 7/21/2021 only mouse wheel scrolling is recorded. Specfically, moving scrollbars with mousedown, mousemove, mouseup will not be interpreted as a scroll user input.

2. Why can't I record a maximized tab?

    Brimstone uses the [chrome.debugger](https://developer.chrome.com/docs/extensions/reference/debugger/) API, which injects a banner into the browser. You need to leave some space for it.

2. Why do I get "You must close the existing debugger first" alerts when I try to record or play?

    You can't start a recording or playback if there is already a developer debugger attached. Brimstone uses the [chrome.debugger](https://developer.chrome.com/docs/extensions/reference/debugger/) API, and can't reuse an existing connection. You can attach a developer debugger **after** the recording or playback has started though.

