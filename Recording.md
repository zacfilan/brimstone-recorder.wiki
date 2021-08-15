# Recording

Still here? Cool. Go to some website. Poke the ![Brimstone Icon](/images/grey_b_32.png) icon to launch the workspace.  

## Recording Tips, Dos and Don'ts.

* Do type slower than normal.

    Brimstone is executing code, including taking a screenshot, for each key you press. If you perform too many user input actions too fast, some events may be missed. Some searches and filters update a chunk of the screen each time you press a key. Be aware of that, slow down and look at the screen for a moment between each keypress. 
    
* Do watch the workspace to see what Brimstone recorded for each user action.

* Do use the mouse scroll wheel for scrolling. Do use it slower than normal.

* Do always end your recording by pressing the 'End Recording' button.

* Do save and organize your recordings.

* Don't move the mouse unless the screen is actually ready for your next user action.

    Outside of Brimstone, I am in the habit of wiggling the mouse around while I wait for the next screen in the browser to render. I am easily bored. *Don't do this when recording in Brimstone.* Brimstone uses your movement of the mouse as an indication that the screen **is** ready for your next user action. 

## Recording Workarounds

* Brimstone cannot record inside of shadow dom components. Here are some possible workarounds.
* For the \<select\> element dropdown: Rather than open the dropdown and scroll, get focus to the element via tab, click or doubleclick, then try a keypress directly on the select. e.g. If your choice starts with o, type o. This will cycle through the choices starting with o. Arrow keys also work. Experiment. 
