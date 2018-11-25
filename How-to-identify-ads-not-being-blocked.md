## Finding The Selector

1. Hit CTRL+SHIFT+C to open the developer tools in inspect mode. 
1. Use your mouse to click the identifying part of the page. For suggested posts, click on the "Suggested Post" text. This will highlight the source html in the dev tools.
    - ![image](https://user-images.githubusercontent.com/1260554/45269103-ee121500-b43c-11e8-9b13-852a995c8e5d.png)
1. Look at the "class" value of the highlighted element. In the image above, it would be "b_1hcf_5oed7"
1. To get the selector/rule, combine the classes with the html element name using periods. In this case, "span.b_1hcf_5oed7". You can see the correct selector in the tooltip while hovering over the element during step 2. You can easily copy the classes by double clicking them in the tools window, which will quickly select the text for you to copy.
1. Open the extension options, expand "Advanced Options", add the selector from the previous step to the "Custom CSS selectors..." text area and close the options
1. After the page reloads, check if the ads are now being properly hidden. If not, try again using the selector of the parent element of the one you used previously until you find one that works, or it makes a mess of FB at which point you can stop.

### If you find a selector that works, please add it on it's own line [here](https://github.com/mgziminsky/FacebookTrackingRemoval/edit/master/src/hide_rules/pending), maybe with a comment, and submit a Pull Request to have it added to the main extension for everyone else.