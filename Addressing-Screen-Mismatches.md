# Addressing Screen Mismatches

After a recording has been made it can be played. During playback the expected screen is repeatedly compared against the actual screen. If they do not match in a specified period, the test is failed. 

## Cycling through the Views

The right card shows the failing screenshot. Clicking on the title of this card, shows 3 views

* Expected View
* Actual View
* Allowed Differences View

## Expected View
The expected view is the screenshot taken when the test was recorded. It is considered "correct" by the fact that the person who recorded the test was satisfied it was correct. That is to say, Brimstone doesn't really know that screenshot is correct, it just knows that some user thought it was when they recorded it.

## Actual View
The actual view is the last screenshot that was taken while playing the test. Brimstone repeatedly takes screenshots waiting for the actual screenshot to
match the expected.

## Allowed Differences View
This view may show difference between Expected and Actual views as red pixels. It may show volatile regions in orange. Pixels in volatile regions are allowed to differ run over run. If pixels in a volatile region were in fact different this run they are shown in yellow. 

### Adding a Volatile Region
If you want to make the current particular red pixels volatile, click the thumbs up button. To add a larger volatile region, use the crosshairs to define one or more rectangles, then click the "thumbs up" button.

### Replace the Expected Screenshot completely
(_not implemented yet_) If the function of the app has changed (correctly) and you want to replace the original expected screenshot with the new actual one, click the TBD button.


