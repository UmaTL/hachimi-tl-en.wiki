This guide will be extremely basic and surface-level to get you started. You will need to supplement it with your own research.

Before you start on something, remember to take a look at the progress page, guides, and ask if uncertain! 
You don't want to be doing duplicate work or something that UmaTL won't accept.

## What is git?
[Git](https://git-scm.com/) is an app built to keep track of changes over multiple files (particularly readable, text-based files) and allow people to work together on such projects in a distributed way. Its main focus is coding, but it can be applied to anything that fits.
It is a cmdline app (the scary black nerd box), but there are GUIs available, which I suggest you use. You can search for these on your own. GitHub has [their own](https://desktop.github.com/download/), which is pretty basic but you shouldn't really need more for contributing translations.


## How does it work?
> [!NOTE]
> Not technically correct, just to get an idea.

At any point you ask it to, git stores all the changes made to the files of a project in something like a zip file. These are called `commits` and represent not only the changes made at a particular time, but also the state of the project when combined with every previous commit. You can choose which files to add to a commit and give it a message describing the changes.
Since they are chronological, every commit is the `child` of another, earlier one.

Commits are grouped together in `branches` which sort of represent a particular topic. While these can exist on themselves, it is common for one branch, usually named `main` or `master`, to represent the "full" project. Other branches can be started from any commit for specific changes or additions, like fixing a bug or adding translations for a story. These branches are then `merged` to bring all changes from these topics together.


## Using it to contribute

Once git and/or a GUI are installed:
1. Click the fork button on the [main repo page](https://github.com/UmaTL/hachimi-tl-en) and follow the instructions. Default should be fine.
1. On your new fork, click the big green Code button and copy the `Local -> HTTPS -> Clone URL`.
1. Open your git GUI, find the `clone` function, and input the URL. Save it to wherever you want.
1. Create a new branch from the latest commit. You can name it anything. Make sure it's `checked out` (= the active branch).

You can now freely edit the files as you want. Whenever you reach a point of meaningful organization, create a commit on your branch. It's up to you to determine when that is. It's recommended not to make *different* changes to the same files without a commit. You should try to split up different actions, like translation and editing, for example. You can also merge commits rather easily, so biasing towards making more tends to be preferred. Unmerging or splitting is possible but much more involved.

Standard practice for commit messages dictates a simple and short (~80 chars) action-oriented summary on the first line (no punctuation), followed by more details if needed below, separated by a newline. An example:
```
Translate Suzuka home interactions

This includes all of her own, as well as any she appears in.
```
Look through the project's commit history to get a better idea and notice any potential project-specific standards. The project might have a guide somewhere too.

Once you're done with everything you wanted to do, check over your branch for any issues, then `push` the branch and create a PR.
Pushing simply uploads your changes to GitHub so everyone can see them. Continued in next section.

## PR
Short for pull request, it's simply a way to notify the maintainers (owners and active developers) of the original project that you've made changes and would like to contribute them.

Open your fork on GitHub and you'll likely see a message near the top saying something about `recent changes`. Clicking the button there will take you to the PR page with correct settings. If not, click `Pull requests -> New`. Check the settings to be sure. The `base` (left) should be the original repo (with `main` branch for UmaTL), and the `head` (right) should be yours with your new branch.
Fill in the details as required and create the PR. That's all! You should receive a message when anything happens to it.

Sometimes you might see a notice that your PR can't be merged. Since this guide is for the inexperienced, you don't need to worry about that in UmaTL's case, I'll take care of it in most cases. If not, you'll be asked about it (likely to determine something or opinion). Of course, learning to deal with these yourself is always helpful if you feel up to it!

> [!NOTE]  
> Do not create or push more commits on a branch after making a PR unless specifically requested.  
> Keep every PR to a specific topic with meaningful organization.


## Cleaning up & future work

Whenever you make changes for a different topic (such as different characters or story types, though it's up to you what makes sense), you should make a new branch. Make sure this new branch starts from a commit on the `main` branch. Commits in other branches might change, getting updates is more difficult and error-prone, etc. Things that will cause issues later. Moving (`check out`) between different branches and creating/deleting them is common practice.
For now, simply `check out` the main branch again to prevent accidents.

When you start on something else later, you should first `pull` on the main branch. This will sync the repo on your pc with the "pull source", downloading any updates (pull new commits!).
This pull source, or *location* of a repo, is also known as a `remote`. It's just a URL like the one you copied earlier, labelled with a name.
Remember that your fork is separate from the original repo! It's common to call your own remote (the fork on GitHub) `origin`, and the original remote `upstream`. I recommend to follow this as it'll make it easier to follow guides and reduce confusion.

There are two ways to deal with this:
- Use the GitHub website to `sync` your fork with the original, and then pull from your fork.
- Use the `add a remote` function in your git GUI to add the original project's (UmaTL's in this case). You can get its URL the same way as before but from UmaTL's original repo, not your fork. Use this remote when pulling.
  - This will depend on your GUI & setup, most will only configure your fork by default. If upstream is already set, just use that.

After this you can create your new branch.