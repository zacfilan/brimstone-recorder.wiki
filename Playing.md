# Play from Beginning

If the current user action card is not the first action rewind the test by clicking the rewind button ![Rewind Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/rewindButton.png).  
Start playing by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png). 

**This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png).

# Resume Play from Failed Step

A common workflow is to play from the beginning, [address a screen mismatch](), then resume play from the failed step to move onto the next issue. This situation is detected by Brimstone. If the current step is a failed step, **then playing from this step will only check the screen, not drive the acion again**.

# Stop Playing

Stop playing by clicking the play icon <img src="https://github.com/zacfilan/brimstone-recorder/blob/master/images/font-awesome/play-solid.svg" alt="alt text" width="32" height="32"> again.

# Play from Step

You can play starting from any step. The app needs to be that state though, else you will get screen mismatches. In other words, the app should look like 
the left screen, the one the action is going to be played on. Navigate to a
particular step and click the play icon <img src="https://github.com/zacfilan/brimstone-recorder/blob/master/images/font-awesome/play-solid.svg" alt="alt text" width="32" height="32">. Play will start from the user action shown in the left screen.

# Resume Playback After Fixing a Mismatch

A common workflow is to play a test, then allow some pixel differences on the failed step. Resume playback detects this condition automatically. To resume playback after a failed step, click the play icon <img src="https://github.com/zacfilan/brimstone-recorder/blob/master/images/font-awesome/play-solid.svg" alt="alt text" width="32" height="32">. Brimstone will not play the user action on the left, that led to the failed step, but rather will start back up immediately checking the fixed expected screenshot against the actual screenshot. 

## Dos and Don'ts.

* Don't use a password manager or chrome autofill to auto populate fields, this can interfere with playback.
* Don't multi-task during playback. Mousing or typing in other applications could affect playback.