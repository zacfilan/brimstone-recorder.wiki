# Recording Clicks

A single click user action generates a sequence of events: mousedown, mouseup, click. Mousedown will generally also change focus to the current element, make it the active element, and blur whatever element had focus before.

While recording we just screenshot *just before* the user presses mousedown. 



## Option 1: Capture mousedown
*not currently used*

Capture mousedown, take the pic then drive just the mousedown event. This requires queuing events up then releasing them after mousedown is driven. 

Unfortunately, I am unable to completely block other mousedown related handling via preventDefault(), stopPropagation(), and stopImmediatePropagation(). Some other handler can add classes or styles to this element before I screenshot. (Perhaps I can use [this](https://chromedevtools.github.io/devtools-protocol/1-3/Input/#method-setIgnoreInputEvents) somehow in the future.)

In paticular, I cannot stop :active state styles from being applied, even when we "capture" mousedown. Why? Because [it's not defined](https://www.nickhart.co.uk/2019/03/12/unusual-behaviour-in-firefox-when-using-preventdefault/). Too bad this isn't a firefox extension. 

For :active styles using this approach would require me to remove the :active pseudo class programmatically. There are a few techniques I could try:

1. blur the element just before I grab the screenshot
2. clone, remove, add clone, screenshot, remove clone, add original element back,

## Option 2: Capture click 

*this is the implementation as of 7/16/2021*

Block (capture) all user action generated events that could change the screen. When I capture click, take screenshot then simulate the click, with the events all unblocked. The :active styling will still be applied on mousedown. The screenshot is taken after mouseup and click. The element may still be :active. However, this works for elements which look the same before mousedown and after mouseup. This works "ok" for most buttons.

This approach fails on "toggle-styled" element/button. Items which persist a styling change after the click event will store that as the expected (pre-click) screen state which is incorrect. Subsequently, during playback the screens will mismatch. The only workaround for now is to mark that as an allowable pixel difference.

## Option 3: Capture click use CSS to clear :active styles
*not currently used*

This only helps when the style change is because of :active, and doesn't fix the issue raised in option 2 above. 

Inject a new 'unset-active' css ruleset (once) into the page that unsets all :active styles I can think of. Block (capture) all user action generated events that could change the screen. When click is captured, add attribute(s) to the element to make this rule have highest precedence. Take screenshot, remove attributes that overwrote css, simulate the click. 

# Window Management for Recording and Playing

## Recording
*Current implementation 8/2/2021* 

When the workspace is opened it is bound to the tab that it was opened from. Any recordings performed are
done on that one tab. 

## Playback

*Current implementation 8/2/2021* 

When the workspace is opened it is bound to the tab that it was opened from. Any recordings performed are
done on that one tab. 

## Issues

* [Record. Disconnect debugger. Record. Makes double recordings.](https://github.com/zacfilan/brimstone-recorder/issues/27)
* [Support multi window recordings](https://github.com/zacfilan/brimstone-recorder/issues/40)
* [Can't switch a non-incognito tab into an incognito tab.](https://github.com/zacfilan/brimstone-recorder/issues/38) 

# Change Proposed

* When the workspace is first opened it is bound to the window, and the tab. 
* When recording started we use the tab.
    *  Send a mesage to see if the tab already has a recorder installed to prevent dups.
* When playing back we detect the mode desired, incognito or not and if that doesn't match the bound tab open a new one.

# How to Record Key events
## Single key
Single key user inputs are characterized by keydown, keypress, keyup event sequence. The keypress event is only triggered on keys that 'show something'. e.g. The Ctrl key does **not** generate keypress. 

### Detection
Currently a keydown is assumed to be enough. It blocks all events while tit takes a screen shot then simulates the 3 event sequence. This must change.

## Chords

Chords are like Ctrl-a or Ctrl-a-delete. These generate n keydowns followed by n keyups. If you follow the behavior of the browser on Ctrl-a (to 'copy-all') Ctrl keydown, a keydown is when the UI changes and highlights the screen. It stays highlighted on the two corresponding keyups.

### Detection

It is reassuring to block everything I can and only simulate, as that raises confidence that playback will work as expected.

#### Option 1: Queue and release

Capture and queue every keydown, keypress, keyup. Simulate them individually. But to do this, I'd need to to queue them all, and let them lag a little bit behind the user. That could work in general. *In order to do that though I would require a way to tell events driven by the player (simulated) from those generated by native user inputs - timestamp encoding?*

#### Option 1: Passive

Let the user inputs bubble, but recognize the pattern of keydowns and keyups. Then when it is completed, send the recorded observation. This requires screenshot on keydown, and then when all the keyups are complete record a chord user input. For Ctrl-a this will be handled by screenshot on Ctrl keydown, then on 'a' keydown the text will highlight, then on keyups, nothing happens. The user would clear it with a subsequent keypress like Delete.

#### Option 2: Block and analyze

All events generated by the user inputs are blocked, and analyzed. When analysis determines the aggregate user action, that is recorded and simulated. For the chord Ctrl-a this would be two keydowns followed by two keyups. Then screenshot and simulate.

# General UI

The UI is vanilla JS, [JQuery](https://api.jquery.com/), and HTML, no other frameworks are used. Some frameworks (like [kendo](https://demos.telerik.com/kendo-ui/)) would need to be [sandboxed](https://developer.chrome.com/docs/extensions/mv3/manifest/sandbox/).

There is a [CSP](https://developer.chrome.com/docs/extensions/mv3/contentSecurityPolicy/) which prevents [some libraries](https://www.telerik.com/forums/kendoui-error-on-load-in-a-chrome-extension#2172726) from being used directly in a chrome extension. So the upshot is you put your UI in a sandbox and postMessage into it from your extension. This actually puts a nice API boundary on the UI IMO, but there is a good deal of refactoring needed to do that, and not quite worth it to me yet.


[Here](https://developer.chrome.com/docs/extensions/mv3/sandboxingEval/) is the chrome extension api documention for that.