## Problem

This may apply to you if:
* All your stashes have disappeared, or have been replaced with a different set of stashes/tabs.
* Tab Stash displays one of the following warnings:
  * It looks like your Tab Stash bookmark folder was moved out of Other Bookmarks.  This may cause problems in the future.
  * Do your saved tabs look right?  Your "Tab Stash" bookmark folder was moved out of Other Bookmarks, and Tab Stash isn't sure which folder to use.
  * Do your saved tabs look right?  You have multiple "Tab Stash" bookmark folders, and Tab Stash isn't sure which one to use.
  * Do your saved tabs look right?  Tab Stash found multiple "Tab Stash" folders in Other Bookmarks, and isn't sure which one to use.

## Explanation

Tab Stash stores all of your saved tabs as standard Firefox bookmarks, in a special "Tab Stash" bookmark folder known as the "stash root".  This folder is created automatically in "Other Bookmarks" the first time you use Tab Stash.

In Tab Stash version 2.5 and older, the stash root was located by searching Firefox bookmarks for any folder named "Tab Stash" and using the oldest folder, regardless of where in your bookmarks it is located.

However, there is a problem with this approach.  In the event of a sync conflict or a backup/restore of your bookmarks, Firefox may need to re-create the stash root, resulting in it getting a newer creation time.  If you have multiple folders named "Tab Stash" anywhere in your bookmarks, Tab Stash may choose the wrong one to use as the stash root.

In newer versions of Tab Stash, the search method has changed to avoid this problem.  Tab Stash instead scans the built-in "Other Bookmarks" folder and uses the first sub-folder named "Tab Stash".  If no "Tab Stash" folder is found there, the older search method is tried, and Tab Stash displays one of the warnings listed above.

## Solution

To resolve all except the first warning listed below, you will need to open the Firefox bookmark manager.  The bookmark manager can be found in the Firefox Menu > Library > Bookmarks > Show All Bookmarks.

### "It looks like your Tab Stash bookmark folder was moved out of Other Bookmarks."

This warning is reported when you have only one "Tab Stash" folder in your bookmarks, but it's located in the wrong place.  Simply click the warning to move the folder back into position.

### "Your 'Tab Stash' bookmark folder was moved out of Other Bookmarks, and Tab Stash isn't sure which folder to use."

This warning is reported when you have multiple "Tab Stash" folders in your bookmarks, and none of them are located directly under "Other Bookmarks".  (For example, they might be located in the bookmarks menu or toolbar, or in a nested folder inside "Other Bookmarks".)  Tab Stash has chosen the oldest of these for use as the stash root, but that might not be correct.

To resolve this, open the bookmark manager and locate the "Tab Stash" folder you want to use and move it into "Other Bookmarks".

### [Tab Stash is showing the wrong items or no items at all, and no warning was given.]
### "You have multiple 'Tab Stash' bookmark folders, and Tab Stash isn't sure which one to use."

This warning is reported when you have multiple "Tab Stash" folders in your bookmarks, at least one of which is located in "Other Bookmarks", and the old and new search methods chose different folders.

1. Open the bookmark manager and locate the "Tab Stash" folder that's *NOT* directly under "Other Bookmarks".  (It may be nested inside a different "Other Bookmarks" folder, or it may be in the bookmarks menu or toolbar.)  This is the "old" folder.
2. *If Tab Stash is showing the correct set of stashes/tabs:*
   * Rename the old folder to something other than "Tab Stash", OR
   * Move the folder's contents elsewhere and then delete the folder.
3. *If Tab Stash does NOT show the correct set of stashes/tabs:* 
   1. Move everything that's inside the old folder into the "Tab Stash" folder which is directly under "Other Bookmarks".
   2. Delete the old folder, which should now be empty.
   3. Reload the Tab Stash UI (close and open the sidebar, or refresh the tab).
   3. Your stashes should once again be visible in the Tab Stash UI.

If you have more than two "Tab Stash" folders, repeat the process above for each "Tab Stash" folder until only the one directly under "Other Bookmarks" remains.

### "Tab Stash found multiple 'Tab Stash' folders in Other Bookmarks, and isn't sure which one to use."

This warning is reported when you have multiple "Tab Stash" folders in your bookmarks, all of which are located in "Other Bookmarks".  This might occur due to a sync conflict or bookmark backup/restore operation.

To resolve this issue, check each "Tab Stash" folder for duplicated and differing items, and move any items you want Tab Stash to manage into the first "Tab Stash" folder.  Then delete or rename the other "Tab Stash" folders.
