## Problem

You have an issue with Tab Stash and haven't been able to get to the bottom of it.

## Explanation

Here's how to collect error logs from Firefox which might be related to Tab Stash.  Note that Firefox includes logs from Tab Stash itself as well as other internal browser components in the same log, so even if you see errors, it's not necessarily indicative of a problem with Tab Stash.

Tab Stash logs usually originate from files named "index.js", "stash-list.js" or "options.js".

## Solution

1. Open a new tab and go to `about:debugging`.
2. Choose "This Firefox" in the sidebar
3. Find Tab Stash in the list of add-ons and click "Inspect". This should open the Firefox developer tools.
4. Click on the "Console" tab in the developer tools to see log messages.
5. Try to reproduce the problem you were seeing before with the console open.
6. Note down what *new* log messages appear in the console (if any).