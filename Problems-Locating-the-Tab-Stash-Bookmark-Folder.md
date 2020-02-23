## Problem

This may apply to you if:
* All your stashes have disappeared, or have been replaced with a different set of stashes/tabs.
* Tab Stash displays one of the following warnings:
  * Your "Tab Stash" bookmark folder was moved out of Other Bookmarks.  This may cause problems in the future.
  * Your "Tab Stash" bookmark folder was moved out of Other Bookmarks, and Tab Stash isn't sure where to find it.
  * You have multiple "Tab Stash" bookmark folders, and Tab Stash isn't sure which one to use.

## Explanation

Tab Stash stores all of your saved tabs as standard Firefox bookmarks, in a special bookmark folder named "Tab Stash".  This folder is known as the "stash root", and is created automatically in "Other Bookmarks" the first time you use Tab Stash.

In Tab Stash version 2.5 and older, the stash root was located by searching Firefox bookmarks for any folder named "Tab Stash" and using the oldest folder, regardless of where in your bookmarks it is located.

However, there is a problem with this approach.  In the event of a sync conflict or a backup/restore of your bookmarks, Firefox may need to re-create the stash root, resulting in it getting a newer creation time.  If you have multiple folders named "Tab Stash" anywhere in your bookmarks, Tab Stash may choose the wrong folder to use as the stash root.

In newer versions of Tab Stash, the search method has changed to avoid this problem.  Tab Stash instead scans the built-in "Other Bookmarks" folder and uses the first sub-folder named "Tab Stash".  If no "Tab Stash" folder is found there, the older search method is tried.

If Tab Stash detects a conflicting or ambiguous folder structure during the search, Tab Stash guesses which folder to use and displays one of the above warnings.

## Solution

To resolve all except the first warning listed below, you will need to open the Firefox bookmark manager.  The bookmark manager can be found in the Firefox Menu > Library > Bookmarks > Show All Bookmarks.

### "Your 'Tab Stash' bookmark folder was moved out of Other Bookmarks.  This may cause problems in the future."

This warning is reported when you have only one "Tab Stash" folder in your bookmarks, but it's located in the wrong place.  Simply click the warning to move the folder back into position.

### "Your 'Tab Stash' bookmark folder was moved out of Other Bookmarks, and Tab Stash isn't sure where to find it."

This warning is reported when you have multiple "Tab Stash" folders in your bookmarks, and none of them are located directly under "Other Bookmarks".  (For example, they might be located in the bookmarks menu or toolbar, or in a nested folder inside "Other Bookmarks".)  Tab Stash has chosen the oldest of these for use as the stash root, but that might not be correct.

To resolve this, open the bookmark manager and locate the "Tab Stash" folder you want to use and move it into "Other Bookmarks".

### "You have multiple 'Tab Stash' bookmark folders, and Tab Stash isn't sure which one to use.", OR no warning was shown but the UI shows the wrong/no tabs.

This warning is reported when you have multiple "Tab Stash" folders in your bookmarks, at least one of which is located in "Other Bookmarks".  Additionally, the stash list may show either no stashes/tabs at all, or stashes/tabs from the wrong "Tab Stash" folder.

To resolve this issue, you will need to review each "Tab Stash" folder and delete, rename, or merge it so that only a single folder named "Tab Stash" remains. 

1. Open the bookmark manager and go to "Other Bookmarks".  The FIRST "Tab Stash" folder that appears in the list is the "new" folder.
2. Locate all the other "Tab Stash" folders in your bookmarks tree.  These are "old" folders.
3. Review the sub-folders of each "old" folder.  Move any sub-folders which contain bookmarks/saved tabs you would like Tab Stash to manage into the "new" folder.
4. Delete each "old" folder, or rename it so it is no longer called "Tab Stash".

*NOTE:* Tab Stash ignores any bookmarks directly under the "Tab Stash" folder, and ignores/does not understand multiple levels of nested sub-folders.  When you are moving bookmarks and folders into the "Tab Stash" folder, make sure to create a folder structure like this, or some of your items may not appear correctly in the Tab Stash UI:

* Tab Stash [folder]
  * Stash 1 [folder]
    * Tab/Bookmark 1
    * Tab/Bookmark 2
    * ...
  * Stash 2 [folder]
    * Tab/Bookmark A
    * Tab/Bookmark B
    * ...

### "Tab Stash found multiple 'Tab Stash' folders in Other Bookmarks, and isn't sure which one to use."

This warning is reported when you have multiple "Tab Stash" folders in your bookmarks, all of which are located in "Other Bookmarks".  This might occur due to a sync conflict or bookmark backup/restore operation.

To resolve this issue, check each "Tab Stash" folder for duplicated and differing items, and move any items you want Tab Stash to manage into the first "Tab Stash" folder.  Then delete or rename the other "Tab Stash" folders.  Make sure to follow the folder structure outlined above.