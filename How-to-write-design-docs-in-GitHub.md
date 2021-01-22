GitHub isn't the most elegant way to write docs, but it's the best way to do it "out in the open." You just need to do some "hacks."

# Suggested workflow

1. Make a folder for design docs.
1. When you want to create a new design doc, make a new branch. [Here's an example.](https://github.com/neel-a-mehta/demo/tree/make-a-doc)
1. Write the first draft of your doc in that branch, using a Markdown (.md) doc.
1. When you want feedback, make a PR that seeks to add your Markdown doc to that folder. [Here's an example.](https://github.com/neel-a-mehta/demo/pull/8)
1. Get reviewers to leave comments. They can comment line-by-line, and you can respond to and dismiss comments.
1. When you want to make updates, edit your Markdown doc and push the latest to the branch. (Others can push changes too!)
1. Repeat the above 2 steps until everyone's happy.
1. When a reviewer is satisfied with your doc, they'll approve the PR.
1. Merge the PR. The finalized design doc will now live in the folder.
1. If someone wants to make changes to the design doc, they'll open a new PR suggesting their changes to the Markdown doc.

To make this work, you have to accept certain the norm that latest approved design docs, and only those, live on the `main` branch. In-progress docs are only in other branches.

You may want to make labels to differentiate doc-related PRs from "normal code"-related PRs.

# Screenshots

Making a PR to add a design doc:

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/9wDssZHPHkckVqR.png)

Giving and responding to feedback:

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/C5ax38g4BdazN43.png)

Approving and finalizing a design doc:

![](https://raw.githubusercontent.com/neel-a-mehta/demo/main/screenshots/4HadFPVRsryKjMi.png)
