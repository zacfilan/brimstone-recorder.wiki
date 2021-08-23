
#### 1. Why does the item **I clicked** have pixel mismatches during playback that look like focus or selected type state styles?
    See [issue 13](https://github.com/zacfilan/brimstone-recorder/issues/13)

    TLDR; Buttons which look different after being clicked will pixel mismatch, mark them as allowable pixel deltas.

#### 2. Why does an item **I didn't click** have pixel mismatches during playback that look like focus or selected type style states?

    This shouldn't happen. You may have moved your mouse while waiting for the screen to render. Re-record that step and verify that you don't move the mouse until the item has the focus you expect.