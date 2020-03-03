Place to document tasks:
### Instructions
Before marking an issue as "Done", document on this page:
- The name of the issue/task
- Who worked on it
- How the work was accomplished (what you did)
- What decisions had to made to perform the work, and how you made those decisions (e.g. consensus, extensive literature search, went with your gut, tarot  etc.)
- How to manage/alter the work product (e.g. how to start/stop jobs, where configs are stored etc.)
- Parts of the task that are blocked or left undone.
- Additional tasks which you discovered that need to be done.

[Set up boards and pages in Github for documentation, work tracking and guidelines](https://github.com/cfa-nm/ABQCRG/issues/1), worked by @ThomasWomack
- Created repo on the cfa-nm github called "ABQCRG" and issue board, with columns "Todo", "In_Progress" and "Done"
- Uploaded plan to wiki: https://github.com/cfa-nm/ABQCRG/wiki/Project-Plan
- Uploaded guidelines to the abqcrg home page: https://github.com/cfa-nm/ABQCRG/wiki
- Solicited feedback on plan and guidelines from other project leaders.
- For instructions on working with plan, read guidelines. To change guidelines, discuss on slack or consult project leaders.

[Make the development wordpress site resemble production](https://github.com/cfa-nm/ABQCRG/issues/2), worked by @ThomasWomack and @KevinABQCRG
- How:
  * Installed "All-in-one WP Migration" Plugin On both prod and dev instances
  * Used plugin to "Export to File" in production instance
  * Used plugin to "Import from File" in dev instance
  * After getting logged out, log back in with "production" instance credentials
  * Go to Settings >> Permalinks and save permalinks again.
- Decided on plugin based on advice from Noel
- Plugin could be useful for managing development in place of a version management repo like github.

