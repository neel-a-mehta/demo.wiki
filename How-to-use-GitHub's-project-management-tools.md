GitHub has a lot of great, free, native project management tools for development teams. Issues and PRs are the familiar ones, but there are a lot of more powerful tools now available. Here's a rundown...

# Using all the features of issues

Issues have a lot of fancy features you can use:

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/9pt9uwzYwMAe5wS.png)

* **Ownership**: a good practice is to assign one or more owners to each issue once they agree to take it on, while leaving unassigned issues without owners. This way it's easy for people to see which issues they can pick up.
* **Labels**: the default set of labels (everything in the picture) is a good starting point, but you can always add more. Prioritization labels (P0, P1, P2...) may be useful here.
* **Projects**: Great for managing separate workstreams. See below.
* **Milestones**: Great for managing sprints. See below.
* **Linked PRs**: A must-have development practice. See below.


# Projects

You can create Kanban-style boards for each project you're working on. Each issue or PR is a card. GitHub offers automations that move cards between lists as the associated issues get worked on (e.g. move to "done" when the PR is closed).

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/3SWApJaSesErPtf.png)

You can customize automations too:

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/8ZMb4rtHWU222HH.png)

## Recommendations

It may help to create one GitHub project board for each separate workstream. The standard "To Do / In Progress / Done" split is probably a good start for Kanban boards.

# Connecting issues with PRs

In a PR description, you can say, e.g., "Fixes #3" (where the number is the number of an issue), which automatically links the PR and the issue. Whenever the PR is closed, the linked issue is automatically closed too!

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/74Tzyu894wm279Z.png)

This also links the PR to the issue on any associated project boards:

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/92M22S4fmjcadfS.png)

## Recommendations

Each PR should label one or more issues. (To connect multiple issues, just say, "Fixes #3, fixes #4, fixes #5".) You may want to include this wording in the PR templates so nobody forgets.

# Non-technical issues

GitHub can also be used to track non-code-related issues (e.g. PM, UX, or design tasks). You may want to affix a `non-technical` label [like in this example](https://github.com/neel-a-mehta/demo/issues/2) to those issues so people know that they can be closed without a PR.

# Milestones

Milestones are great ways to manage work for sprints. The feature is hard to find: go into the Pull Request tab and hit the "Milestones" button. You can set a deadline for the Milestone too (usually the end of the sprint).

Then go into each Issue's page to add it to a Milestone. [Here's an example](https://github.com/neel-a-mehta/demo/issues/6).

As you close Issues, the progress bar on the Milestone page will update. [Here's an example](https://github.com/neel-a-mehta/demo/milestone/1). This makes it easy to see your success at the end of each sprint.

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/49eeRrYmbEJNP2q.png)

# Discussions

Design- or project-related discussions you want to have out in the open can be done with GitHub's native Discussions feature. You have to enable it from the Settings page first, though.

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/8BSu8u2MRxtsurC.png)

## Recommendations

Since Issues are pretty hard to find once they're closed, long-running debates should be held in Discussions instead of in Issues.

# Summary

Here's the best way to map common project management tasks to GitHub:

* Assigning owners / DRIs: use the "Assign" feature of Issues
* Prioritization: apply P0, P1, P2... labels
* Sprints: create a new Milestone at the start of each sprint, and assign Issues to it
* Juggling different workstreams: create a new Project for each (can also use labels)
* Non-technical tasks: just use a "non-technical" label on the Issue