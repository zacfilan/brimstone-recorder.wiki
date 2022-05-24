# Installing
The latest release of the extention is downloaded from [here](https://chrome.google.com/webstore/search/brimstone-recorder?hl=en). 

Once you have installed it, you should [pin the extension](https://www.google.com/search?q=how+to+pin+chrome+extension) icon to the toolbar.

![Pin Extension](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/pinExtension.png)

# Set Some Chrome Flags

It is recommended that you [set the following command line flags](https://www.chromium.org/developers/how-tos/run-chromium-with-flags/) to your shortcut that launches chrome
    
    --silent-debugger-extension-api --js-flags=--expose_gc

The first removes a banner that would otherwise be injected by Chrome everytime the extension is recording or playing, this affects the viewport height.

![image](https://user-images.githubusercontent.com/4932744/170063699-81929c91-ab14-4795-b44e-835a6a36aecd.png)

Brimstone can happily work around this by resizing the viewport automatically, but it slows down recording and playback speed. So use this flag to just get rid of it.


The second allows Brimstone to manually request garbage collection for the app under test. This makes it much easier to detect leaks in the application
you are testing in just a few steps. 

# Install an Ad Blocker

For the love of God, and your own sanity install a quality ad blocker extension. Ads can severly hinder the performance of the recorder. The main reason for this, is that ads can repeatedly refresh and induce navigations which trigger callbacks to, blah blah blah. It just slows down recording to the point where you give up. If you want to test Ads, this is not the droid you are looking for. Also enable your ad blocker [extension to work on incognito pages](https://www.google.com/search?q=how+to+enable+chrome+extensions+in+incognito).

# Disable or uninstall password managers

Anything which saves you from manually making keystrokes or mousemoves, will muck with recording and playback. The recorder records, user generated key and mouse events and uses those to define the recording, and plays them back later. Password managers circumvent this so wouldn't be in the recording, and interfere with the playback. Get rid of em when you are recording or playing.

# Let's Go!

## Launch the Workspace

Poke the extension icon to launch the workspace ![Brimstone Icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/launchIcon.png). 

### Incognito Access

On the first launch of the extension it will ask for incognito access.

![incogito request](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/icog.pbg.png)

This is normal, and should be granted. 

![incogito granted](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/icogOk.png)

Allowing for tests to be recorded and played back incognito makes tests more **portable**. Portable in the sense that a test you record will play back correctly for someone else.

## Default Workspace View

The workspace is the main control window for your recording and testing session. Version v1.10.1 is described below. Newer versions
may look different.

![Workspace](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/workspace.png)

1. Load icon. Use this to load a pre-recorded test from the local filesystem.
2. Save icon. Use this to save the current test to the local filesystem.
3. Trach icon. Use this to clear the current test from the session. Does not affect filesystem. 
4. Menus. Descibed later.
5. Rewind icon. Use this to rewind the recording to the first step. Does not drive the browser.
6. Back icon. Use this to move back one step in the recording. Does not drive the browser.
7. Record icon. Use this to start or continue a recording.
8. Play icon. Use this to play the current recording, from the current position into the browser. This drives the test into the browser.
9. Forward icon. Use this to move forword on step in the recording. Does not drive the browser.
10. Fast forward icon. Use this to seek to the last step of the recording. Does not drive the browser.
11. Action card. This shows the user action performed in this step.
12. Result card. This shows the screenshot expected prior to the next action card.
13. Thumbnail area. Thumbnail images of the entire test are displayed here allowing for random access to a particular step in the test.
14. Infobar area. Various information is displayed here during use.  

## Recording View

*documentation coming soon*

## Playing View

*documentation coming soon*

## Test File Formats

There are two test file formats that Brimstone understands: zip and json. A zip file type test represents a single recording. This zipfile contains a description of all the actions in the recording, along with screenshots.  

    // iteration.zip contains 

      test.json // this json contains desciptions of the actions in this recording along with filenames to their screenshots
      screenshots/*.png // all the screenshots needed to describe this recording

A json type test represents a playlist of recordings (and/or playlists) 
    
    // loop3.json contains

    {
      "author": "zac",
      "description": "loop 3 times",
      "play" : [
        { "name": "iteration.zip" },
        { "name": "iteration.zip" },
        { "name": "iteration.zip" }
      ]
    }

A playlist is a recursive data structure. A playlist contains a list of filenames in the play property. These filenames can be zip type (recording) or  json type (playlist). Complicated tests can be built up using playlists. In the previous example, we perform "looping" in a test by recording one iteration of the loop into test "iteration.zip", and then including that iteration (via name) many times into the "loop3.json" playlist. 

The following example shows a loop of 7 iterations
 
    // loop7.json contains

    {
      "play": [
        { "name": "loop3.json" },
        { "name": "iteration.zip" },
        { "name": "loop3.json" }
      ]
    }

## Loading Tests

Tests are stored locally in a directory specified by the user. You should store all your tests under the same well named root directory. Nested subdirectories under here are fine.

### Loading a single test

A single test can be loaded either by clicking the ![load icon]() or via the menu. 

![File->Load Test](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/fileLoadTest.png).

### Loading multiple tests (suites)

Multiple tests can be loaded by standard multi-select file user interaction: [Contol]-click or [Shift]-click multiple file names in the loader. Test order is determined by lexical filename order, regardless of the order in which you multi-select. (In order to have strict control, instead of multi-select define a top level playlist and load that single file.) 

#### Loading first playlist

Javascript is strict about local file access. In order to load a playlist, it must ultimately be resolved into zip file handles. This means you need to 
allow javascript access to files that the playlist refers to, directly or indirectly. This is accomplished by allowing access to ALL files under a well
named testing directory that you will be prompted for.

## Saving a Test

*documentation coming soon*

# Recording

## Start a new recording

If there is a previously recorded test in the workspace, clear it by clicking the trash icon ![Trach icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/trashIcon.png).  

To start a new recording, click the Video Recorder icon ![Record icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/recordIcon.png).  
Then type the url you want to start recording from into the prompt popup, or re-use the last remembered one.  
![Url Prompt](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/urlPrompt.png)  
The record icon should turn red, ![Red Record](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/redRecord.png) and the browser should navigate to your URL. **This action will take over the current active tab of the browser.** Focus has already been given to your web app. You are now ready to start recording user actions in your web app.

## Recording User Actions

You can start using your application via mouse or keyboard actions. Recording requires you to slow down your interaction with the browser, as well as keeping any eye on the expected screen in the Brimstone workspace. This can take some getting used to. When you move the mouse, or type, Brimstone will change the mouse cursor. For example, when you move the mouse, the mouse cursor will change to ![mousemove](https://github.com/zacfilan/brimstone-recorder/blob/master/images/mouse.png). You shouldn't start a *different* user action (e.g. don't click the mouse) until both:

1. the mouse cursor returns to normal and
2. the expected screen (right card) in the Brimstone workspace looks correct to you

Waiting for the mouse cursor to return to normal insures that Brimstone knows that you are done with input-ing the current action, and starts periodic sampling of the the application screen. This is reflected in the expected screen (right card) of the Brimstone workspace.
Waiting for the correct expected screen in the right card of the Brimstone workspace, insures that you have determined that the app really is done with your last action, before you start the next one. 

## Resume/Append to a recording.

If there is already a recording in the workspace it is possible to record over any tail of it. Set the current step to the one you want to record over.  
Click record icon ![Record icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/recordIcon.png). **This step and all past this point will be deleted!**  
The record icon should turn red ![Red Record](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/redRecord.png).  
The browser will **not** navigate. **This action will take over the current active tab of the browser.** Focus has already been given to your web app. You are now ready to start recording user actions in your web app. All user actions recorded will be appended to the just truncated test.  

## Understanding the recorder

Understanding what is inside a recorded user action can help you record them successfully. A user action contains an action type ('click', 'mousemove',  etc.), some type specific paramters ( 'x', 'y' cordinates for a 'click' for example) aling with the required **starting** screenshot to perform that action. It is NOT recorded with the screen state when the action completes. For example, consider a mousemove action that you want to perform from the current state to a button. 

| You | Brimstone |
| --- | --------- |
| Look at the screen and say to yourself "yup that looks right, I will start my mousemove", and you start moving the mouse. | Will update the **starting** screenshot in a 'mousemove' type. Then change the mouse cursor to ![mousemove](https://github.com/zacfilan/brimstone-recorder/blob/master/images/mouse.png). |
| Stop moving the mouse when it is over the button. | Reverts the mouse cursor to normal, records 'mousemove' action. Starts sampling the the actual screen every 500ms and updates the 2nd card in the workspace with the screenshot. | 
| Wait for the hover of the mouse over the button to trigger the button styles to change. | Keeps on sampling the actual screenshot and updating the second card. |

This pattern is then repeated for the next action, e.g. a mouse click.

| You | Brimstone |
| --- | --------- |
| Look at the screen and say to yourself "yup that looks right, I will click this button", and you do. | Will update the **starting** screenshot for this click, by using the last screenshot periodically sampled prior to this click. The click action will be recorded. Periodic screen sampling will start again. |
| Wait for the result of the click to update the screen as you expect. | Keeps on sampling the actual screenshot and updating the second card. |

etc.

### mousemove

When you start moving the mouse, Brimstone snapshots the screen to record the starting state prior to your mousemove action. The mouse cursor will be changed to ![mouse](https://github.com/zacfilan/brimstone-recorder/blob/master/images/mouse.png). Once you stop moving the mouse for an option configurable amount of time (default 500ms), the mouse cursor will return to normal, and your mousemove to the current position will be recorded.
 
### key sequence

When you start typing Brimstone will queue the keypresses, and change the mouse cursor to a keyboard ![keyboard](https://github.com/zacfilan/brimstone-recorder/blob/master/images/keyboard.png). Once you stop typing for a option configurable amount of time (default 500ms), the mouse cursor will return to normal and your sequence of keys will be recorded as a typing action. Most of the time it suffices to type at a normal speed. However, if you want to record the screen state after each keystroke (e.g. to verify a list is filtered/populated correctly every time you press a key) then just type slow enough to see the recorded state in the workspace after each key.

### mouse left click

Single clicks are recorded atomically.

### mouse right click

Right clicks are recorded atomically.

### mouse left double click

Mouse left double clicks are recorded atomically.

### mouse wheel sequence

When you start spinning the mousewheel Brimstone snapshots previous screenshot to record the starting state of your mousemove action. The mouse cursor will be changed to ![mouse](https://github.com/zacfilan/brimstone-recorder/blob/master/images/scrolling.png). Once you stop moving the wheel for an option configurable amount of time (default 500ms), the mouse cursor will return to normal, and your mouse wheel sequence action will be recorded.

### select change events

This one is a bit technical, and deals with the fact that user actions you perform inside the "shadow DOM" are not directly recordable. e.g. Common HTML dropdown options are in the shadow DOM. If you don't know what the shadow DOM is, don't worry you should be able to ignore it, and Brimstone should "just work". When the actual value is selected in the shadow DOM, the value of the element will change and Brimstone will be able to record it this change.

### Dos and Don'ts.

* Don't start a *different* user action until the mouse cursor is in a normal state. 
* Don't use a password manager or chrome autofill to auto populate fields, this is invisible to the recorder.   
* Do watch the workspace to see what Brimstone recorded for each user action.  
    Just before you record an action, you are tacitly saything that the expected (2nd) screen is in the correct state after executing the _previous_ action. Only you know if your app is truely working _correctly_. Brimstone can only tell you when it is working _differently_.  
* Do use the mouse scroll wheel for scrolling.   
* Do always end your recording by pressing the 'End Recording' button.  
* Do save and organize your recordings.  
* Don't move the mouse unless the screen is actually ready for your next user action.  
    Outside of Brimstone, I am in the habit of wiggling the mouse around while I wait for the next screen in the browser to render. I am easily bored. *Don't do this when recording in Brimstone.* Brimstone uses your movement of the mouse as an indication that the screen **is** ready for your next user action.  

## Stop a recording

Stop a recording by clicking the Video Recorder icon ![Red Record](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/redRecord.png) again, and it should revert to its inactive state ![Record icon](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/recordIcon.png). This will capture the final expected state for the last user action recorded.

## FAQ
Q: Why is the mouse cursor changing to these funny pictures?
A: Brimstone uses these to inform you that it is in the middle of recording a complex action. Don't start a *differnt* action type 

Q: How do I record scrolling?  
A: Only mouse wheel scrolling is recorded. Specfically, moving scrollbars with mousedown, mousemove, mouseup will not be interpreted as a scroll user input.  

Q: Why can't I record a maximized tab?  
A: Brimstone uses the [chrome.debugger](https://developer.chrome.com/docs/extensions/reference/debugger/) API, which injects a banner into the browser. You need to leave some space for it to maintain the requested recording size.  

# Playing

## Play from Beginning

If the current user action card is not the first action rewind the test by clicking the rewind button ![Rewind Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/rewindButton.png).  
Start playing by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png). 

**This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), and the test will be driven into the browser.

## Resume Play from Failed Step

A common workflow is to play from the beginning, [address a screen mismatch](https://github.com/zacfilan/brimstone-recorder/wiki/Addressing-Screen-Mismatches), then resume play from the failed step to move onto the next issue. This situation is detected automatically by Brimstone. If the current step is a failed step, **then playing from this step will only check the screen, not re-drive this failed user action into the browser**.

Resume play from a failed step by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png), on a failed step. **This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), and play will resume from the failed step.

## Resume Play from a non-Failed Step

This is a less common action, but is still supported. It requires the active tab of the browser to be in the correct state to drive the current user action. Resume play from a non-failed step by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png), on a non-failed step. **This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), the user action will be driven into the browser and play will resume.

## Stop Playing

Stop playing at anytime by clicking the play icon again ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), it will revent to its inactive state ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png), and play will stop.

## Dos and Don'ts.

* Don't use a password manager or chrome autofill to auto populate fields, this can interfere with playback.
* Don't multi-task during playback. Mousing or typing manualy in other applications could affect playback. Put your hands in your pockets.)

# Editing

Loaded tests may be edited. Actions may be deleted, and expected screenshots altered or changed.

## Deleting an action

To delete the action current displayed you can click the delete action icon ![](), or use the Edit menu. This delete only occurs to the loaded image of the test, it is not automaticaly saved to disk. You must do that manually.

## Deleting all prior actions

It is possible to delete all the actions before the one currently displayed. To do this use the edit menu. This delete only occurs to the loaded image of the test, it is not automaticaly saved to disk. You must do that manually.

## Deleting all future actions

It is possible to delete all the actions after the one currently displayed. To do this use the edit menu. This delete only occurs to the loaded image of the test, it is not automaticaly saved to disk. You must do that manually.

# Failed Actions/Screen Mismatches

After a recording has been made it can be played. During playback the expected screen is repeatedly compared against the actual screen. If they do not match in a specified period, the test is failed, and the "Differences View" is shown.

## Cycling through the Views

The right card shows the failing screenshot. Clicking on the title of this card, shows 3 views

* Expected View
* Actual View
* Differences View

### Expected View
The expected view is the screenshot taken when the test was recorded. It is considered "correct" by the fact that the person who recorded the test was satisfied it was correct. That is to say, Brimstone doesn't really know that screenshot is correct, it just knows that some user thought it was when they recorded it.

### Actual View
The actual view is the last screenshot that was taken while playing the test. Brimstone repeatedly takes screenshots waiting for the actual screenshot to
match the expected.

### Differences View

This view show differences between Expected and Actual views. It shows unexplained pixel differences as red pixels. It shows unpredictble pixels in orange. Unpredictable regions are allowed to match, or not, run to run. (An example of an unpredictable region might be a clock that shows the current time.) If pixels in an unpredictable region, in fact did not match this run, they are shown in yellow. 

## Correcting Pixel Differences 

When Brimtone shows you red pixels in the Differences View you need to deal with them. These are potental errors in the application. Red pixels are how
Brimstone alerts you that something unexpected happened. Pixel differences manifest as red pixels in the Differences View. There are 6 ways to correct pixel differences. Correcting the pixel differences involve drawing rectangles and/or clicking one on the correction action buttons.

### Correction Action Buttons

There are 3 correction buttons: The question mark, the iron, and the checkbox. The question mark is used to identify a screen region that is *completely* unpredictble run-over-run. As an example consider a date/time. The iron is used to identify a screen region where some of the pixels in that
region are unpredictable run-over-run. As an example consider anti-aliased pixels. The checkmark button is used to replace expected
pixels with actual pixels. As an example consider an application update. The undo button removes all drawn rectangles and corrections, and allows you to start over. 

### Drawing Rectangles/Defining Corrections
One or more rectangles can be drawn directly on the Differences View. Use the cross-hair to define one or more rectangles, then click the correction action button to appy that correction type to all the rectangles. Repeat for different correction types. Corrections, and drawn rectangles, on the current action, can be removed by clicking the undo corrections action. 

#### Auto-Correction
Each rectangle **correction** will be saved. A correction, is set of pixels from the expected screenshot that did not match, and the correspnding set from actual screenshot that was used to replace them. These two sets together are the **condition** of the correction. The later actual set is also called the **fix**. The fix from a correction *can be* automatically applied later. When **auto-correction** is enabled, when a fail occurs, each correction's condition is evaluated against the current step. If the condition exactly matches, then the fix is applied. Corrections expire when the current workspace is cleared.

### 1. Mark *all* the specific red pixels *correct* w/o a rectangle.

When the entire actual screenshot for this action is correct, the expected screenshot is not, and this correction only applies to this action, then use this option to remove all the red pixels. This can happen when the recording was made hastely. i.e. You didn't really make sure that the expected screenshot that was recorded, was actually correct. This can also happen if the application changes, correctly, due to a code change, for example, and this change produces a different screenshot than before.

This option is selected by clicking the "Checkmark" button without drawing any new rectangles. All the red pixels, (and any previous corretions on this action) should dissappear. This type of correction applies to just the current action, and does not participate in auto-correction of future actions.

### 2. Mark red pixels as *correct* with a rectangle.

When the actual screen red pixels are correct, and this correction also could apply to subsequent actions, then use this option. (and some other red ones should be marked unpredictable for example), or you have a orrection that could appli draw a rectangle around them and then press the "Checkmark" button. Just the pixels in that rectangle will be replaced with the actual pixels. The other red pixels will be left alone. 

### 3. Mark *all* of the specific red pixels as *unpredictable*.

**this is currently not implemented**

When every red pixel is unpredictable choose this options. The only time this really is applicable in practice is if there are false red pixels due to what looks like anti-aliasing. This looks like extra outline type curves on letters or images. To choose this option click the "Question Mark" button. The red pixels will all become orange. This correction becomes available for auto-correction.

### 4. Mark *some* of the specific red pixels as *unpredictable*.

This is a subcase of the previous, that is actually more likely to be used in practice. Often a region of the screen is different each time the step executes, by design of the application being tested. An example would be the current time or date. In cases like this, draw a rectangle around the area, and click the "Question Mark" button. An orange rectangle will be drawn that indicates *every* pixel in this rectangle is unpredictble. The ones that actually mismatched (this time) will be highlighted in yellow. This correction becomes available for auto-correction.

### 5. File a bug against the application. The pixels are red because the application you are testing isn't working as you expect.
Brimstone will catch real bugs in the application you are testing. When this happens you should file it as a bug and let the test stay in failed state until the fix is made, and you can retest it. 

### Clearing allowed edits
*documentation coming soon*

# Options

Brimstone's behavior can be tweaked by options that are accessable by right clicking the icon extension and clicking "Options".

![Options](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/options.png)

![Brimstone Options](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/boptions.png)