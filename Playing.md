# Play from Beginning

If the current user action card is not the first action rewind the test by clicking the rewind button ![Rewind Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/rewindButton.png).  
Start playing by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png). 

**This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), and the test will be driven into the browser.

# Resume Play from Failed Step

A common workflow is to play from the beginning, [address a screen mismatch](https://github.com/zacfilan/brimstone-recorder/wiki/Addressing-Screen-Mismatches), then resume play from the failed step to move onto the next issue. This situation is detected automatically by Brimstone. If the current step is a failed step, **then playing from this step will only check the screen, not re-drive this failed user action into the browser**.

Resume play from a failed step by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png), on a failed step. **This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), and play will resume from the failed step.

# Resume Play from a non-Failed Step

This is a less common action, but is still supported. It requires the active tab of the browser to be in the correct state to drive the current user action. Resume play from a non-failed step by clicking the play icon ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png), on a non-failed step. **This will take over control of the active tab in the browser.** The icon will turn green ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), the user action will be driven into the browser and play will resume.

# Stop Playing

Stop playing at anytime by clicking the play icon again ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playingIcon.png), it will revent to its inactive state ![Play Button](https://github.com/zacfilan/brimstone-recorder-documentation/blob/main/playButton.png), and play will stop.

## Dos and Don'ts.

* Don't use a password manager or chrome autofill to auto populate fields, this can interfere with playback.
* Don't multi-task during playback. Mousing or typing manualy in other applications could affect playback. Put your hands in your pocket.)