# Launch the workspace

Poke the extension icon to launch the workspace ![Brimstone Icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/launchIcon.png). 

# Workspace

The workspace is the main control window for your recording and testing session. Version v1.1.1 is described below.
![Workspace](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/workspace.png)

1. Load icon. Use this to load a pre-recorded test from the local filesystem.
2. Save icon. Use this to save the current test to the local filesystem.
3. Trach icon. Use this to clear the current test from the session. Does not affect filesystem. 
4. Help icon. Use this to access the documentation for Brimstone Recorder (i.e. this wiki).
5. Bug icon. Use this to look for or file new bugs and issues (i.e. the issues tracking for this github project). 
6. Rewind icon. Use this to rewind the recording to the first step. Does not drive the browser.
7. Back icon. Use this to move back one step in the recording. Does not drive the browser.
8. Record icon. Use this to start or continue a recording.
9. Play icon. Use this to play the current recording, from the current position into the browser. This drives the test into the browser.
10. Forward icon. Use this to move forword on step in the recording. Does not drive the browser.
11. Fast forward icon. Use this to seek to the last step of the recording. Does not drive the browser.
12. Allow differences icon. This is used to allow differences when the actual screenshot does not match the expected screenshot during playback.
13. Undo allow differences icon. This removes the allowed differences previously set.
14. Replace expected with actual icon. This will replace the expected screenshot with the actual screenshot.
15. Action card. This shows the user action performed in this step.
16. Result card. This shows the screenshot expected prior to the next action card.
17. Thumbnail area. Thumbnail images of the entire test are displayed here allowing for random access to a particular step in the test.
18. Infobar area. Various information is displayed here during use.  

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
Start using your application 'normally'. When Brimstone observes what it considers to be an atomic user action it will record the screen, and update the action card of the workspace. The following user actions are recordable.

1. keypresses*
2. mouse left click
3. mouse right click
4. mouse left double click
5. mouse wheel scroll**
6. select change events***

*Keypresses are queued and recorded when the user has stopped typing for a configurable amount of time (500ms). Most of the time it suffices to type at a normal speed. However, if you want to record the screen state after each keystroke (for example to verify a list is filtered/populated correctly every time the user presses a key) just type slow enough to see the recorded state in the workspace after each key.

**Mouse wheel scroll events are (as of v1.1.1) aggregated in such a way the first may not update the browser. This is a known issue that will fixed.

***Events that happen inside of the shadow DOM are not recorded. The event will be registered and recorded when the actual value changes.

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


