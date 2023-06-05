_Everything starts with an issue on Linear._

## Linear Issue
Create an issue on Linear. Give the issue a detailed description so that another developer can work on it without asking you for more details.

You have to estimate the time for this issue. You see our implementation below.

| Identifier | Description | Time spent |
| ------ | ------ | ------ |
|   XS   |up to one hour|< 1h|
|   S    |up to half a day|< 4h|
|   M    |up to one day|< 8h|
|   L    |up to three days|< 3d|
|   XL    |up to one week|< 1w|

## GitLab Branch
Create a branch with the git branch name of the Linear issue (e.g. `zfm-12-activity-logging`, you can copy the name from linear by clicking the clipboard-icon) and publish the branch to GitLab. In GitLab go to your just created branch and create a merge request on GitLab with the status 'Draft' (e.g. _Draft: ZFM-12: Activity logging_).

Now you can work on your branch. Have fun!

## GitLab Merge Request
When you finished your work on the issue you can mark the merge request as 'Ready'. After that you as a requester have to clear out all merge conflicts. At the end you select a reviewer.

## Review
If the reviewer has something to change, find a solution and implement it. After the last review your merge request will be merged.

## Closing
Comment your complete time spent on this issue and update the estimate time according to the estimation table above.