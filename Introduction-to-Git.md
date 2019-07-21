This is written as a guide for current developers using SVN who have forked the git repository. It presumes you have completed [[Developer Setup]], and will mostly focus on the GitKraken client.
If you are a main dev on the project you can ask to be added as a collaborator to the main repository, thus simplifying a lot of the steps in the following guide (particularly about staying up to date with latest and sharing your changes). See [[Introduction to Git (for collaborators)]] instead of this page.

# I just did the [[Developer Setup]], what am I looking at?!
Hopefully you are looking at something like this:  
![image](https://user-images.githubusercontent.com/1453936/61592764-57bb8d80-abcf-11e9-93c5-8cecdcc39f2d.png)  

At the top of the window you can see tabs for each repository you currently have open. In this case it is just the one we care about.
Below the tabs you can see drop downs for changing repository and branch, followed but buttons for a few of the most commonly used git operations.
On the left panel you can see details about your repository:
* LOCAL lists the branches you have locally, some of these might be only local to you, some might match remote ones.
* REMOTE lists the connections you have to remote repositories. In our case we only have the connection to the fork you created during [[Developer Setup]], but you can add other repositories here as well, for instance the original one your forked from (normally called upstream).
* PULL REQUESTS lists any open pull requests that belong to you.
* TAGS and SUBMODULES aren't important to understand now.

In the middle of the window is the commit history. This will show all commits in all branches in your local repository and how they relate. Currently the list is flat and linear, however as soon as branches are introduced it will become a set of parallel forking and joining lines.
This list also shows you what commit your branches are synced to. Here you can see there is only the master branch and it is synced to the latest commit.

On the right of the window is a contextual details panel. Currently it is showing details on the commit you have selected in the middle panel, it can also show your locally modified files list.

# Keeping up to date!
Before starting modifying anything we need to do some minor configuration so we can get the latest changes from the main repository.

<details><summary>Why?</summary>
You made a fork of the main repository, which is essentially a copy of that repository at that point in time. Later updates to the main repository won't show up in your fork unless you get them yourself!
One way to do this is to add the main repository to the local list of repositories that you can see in GitKraken. Once you do this you can pull the latest changes directly from it whenever you want them. 
</details>

1. On the left panel hover mouse over the REMOTE label, a green `+` button should appear, click it. This should open the Add Remote dialog.
2. Select GitHub.com and click on the drop down. The main repository should be listed there (and any other public forks as well possibly). Select the main repository (billw2012/Caveman2Cosmos) and click the green `Add Remote` button.  

The new remote should appear in the list, along with its branches. You will also now see new commits from the main repository in your commit list, along with branch labels:
![image](https://user-images.githubusercontent.com/1453936/61596365-5c496b80-abfa-11e9-8aa7-b662a087fd8e.png)

To update your branch from the main repository you can:
1. Make sure your branch is active (double click it in the LOCAL list), it should be green if it is active.
2. Right click on the branch in the remote that you want to update from and select `Fast-forward <your branch> to <main repository>/<branch>`, e.g. `Fast-forward master to billw2012/master`. If `Fast-foward...` isn't available it indicates your branch has commits that aren't in the branch you want to update from. In this case you instead do `Merge <main repository>/<branch> into <your branch>` (or `Rebase ...` if you know what you are doing). This is a branch merge where you will need to resolve any conflicts that arise.
<details><summary>Conflicts</summary>
Unless you are doing extensive changes conflicts are unlikely. If they do happen you will need to consult with other developers on [the forum](https://forums.civfanatics.com/forums/civ4-caveman-2-cosmos.449/) or [discord](https://discord.gg/YC6muzx).
</details>

# I want to do something!
Okay lets do some things!

## Making a branch.

> Wait, making a branch? I just want to do a few changes though!

Yep! Git is all about those branches. You are never working in master (trunk) unless you are a repository collaborator/owner integrating other peoples pull requests (we will get to that later).
So before you start working on something new you should make a branch for it. Luckily it is trivial and instant. There is NO cost to making branches with respect to space or time in Git.

In GitKraken making a branch can be done by clicking the Branch button on the toolbar, or right clicking on an existing branch and selecting `Create branch here`. You can then type in a name (the usual form is lowercase-with-hyphens), hit enter and you have a branch. GitKraken will automatically switch you to it, keeping your uncommitted changes (which means you can make a branch for changes you already made).

<details><summary>More about your new branch</summary>
Note that you have created a *local* branch. Nobody else will see it until you Push to GitHub. You can create, use, merge and delete branches locally without ever sharing them with anyone else. Having multiple local branches is a common thing. If you want to quickly try something out you can make a branch, try out the thing (say a code change), the when you are done experimenting you commit your changes into that branch and switch back to your original one. If you like the changes you can merge them back, or just discard them and delete the branch totally. All these operations are quick and easy.
</details>

## Modifying files.

Just go ahead and modify them! Git tracks changes to files in real time. If you make a change to a file and save it, it will show up in the changed file list immediately.

<details>
<summary>How is "changed" defined?</summary>
"Changed" generally refers to if the file content is different from what is already committed. If you make an edit to a file in a text editor and save it, the file will show up in the changed files list. If you then undo the change *in the text editor*, the file will disappear again from the changed list. You do NOT need to revert it explicitly. i.e. Git doesn't care about time stamps, and in normal circumstances you don't use explicit commands to mark a file as edited or changed (although it is possible to do).
</details>

If you have a commit selected (and so the right hand panel is showing the commit details) then you get a little notification panel at the top right indicating that there are changes:  
![image](https://user-images.githubusercontent.com/1453936/61592841-3effa780-abd0-11e9-8183-257b0be05786.png)  

Click the `View change` button to see the changes. 

<details>
<summary>What is Staged and Unstaged?</summary>
The changed files are divided into `Unstaged Files` and `Staged Files`. Git allows you to commit changes to one part of a file without committing changes to another part of the *same file* using the staging mechanism. First you "stage" all the changes you want in your commit, then you actually commit those staged changes. This allows you to make commits that are logically coherent instead of just all the stuff you happen to have changed. In practice this won't be a regular thing, more normally different tasks are separated into separate branches, which we will cover later.
</details>

## Committing changes locally
You can now click on files in the `Unstaged Files` list and see a diff view of your changes. You will note you can discard or stage individual changes within the file here. Alternatively you can just click the green `Stage all changes` button to mark all changes as ready to commit, or the individual `Stage File` button that appears next to the listed files when you mouse over them. 

Once your `Staged Files` list contains the changes you want to commit you can type in a summary and optional description of your changes in the `Commit Message` area at the bottom right, and click the green `Commit changes to ...` button.

Now your changes are safely committed into your current *local* branch, and should show up in the commit list in the middle of the window. You can do this multiple times, without needing to push these changes to a remote repository (e.g. your repository on GitHub). 

## Pushing changes to GitHub
When you want to share all your locally committed changes with other people you need to push them to a location other people can access them. Normally this would mean first pushing them to your own fork on GitHub, and then making a pull request to the main repository. 

Lets start with pushing to your GitHub fork:
1. Click the Push button in the toolbar. You are done!  

<details><summary>What did I do?</summary>
Push sends all local commits in the currently selected branch to its matching branch in the remote repository. Files that are modified or staged but not committed are NOT sent. Other branches are NOT sent.
</details>

Next you want to get these changes into the main repository. We will do this with a GitHub feature called a pull request.
Simply put this is you saying "take my changes from this branch". You tell them what branch of yours contains the changes you want them to take, and what branch you want them to put them in on their repository. So maybe you just completed a new feature in a branch called 'feature-new-city-ai'. You can make a pull request to the main repository requesting that they merge 'feature-new-city-ai' from your repository to the 'continuing-ai-development' branch on *their* repository.

### Creating a pull request:
1. Right click a local source branch for the PR and select the `Start a pull request to ...` or `Push <branch name> and start a pull request` option, this will bring up the `Create Pull Request` dialog.
3. Make sure the `From` and `To` sections are correct. `From` should be your repo `<Your name>/Caveman2Cosmos`, `To` should be `<Their Name>/Caveman2Cosmos`. The branches should be correct already. You can PR from any branch to any branch but normally you will want your feature branch to their master.
4. Give the request a title and description.
5. Click green `Create Pull Request` button.
6. Owners of the target repository will be notified and will respond in their own time, and you are free to continue working *in another branch*. This bit is important. A pull request always contains the latest changes in the From branch. So if you were to continue working in the same branch locally and then push those new changes they would ALSO get merged by the pull request. This is by design, so that you can respond to requests for changes in the pull request easily. If your continuing work relies on the contents of the branch in the PR then you can always merge it locally into another branch, or just create a new branch FROM the PR branch.

<details><summary>More details on pull requests</summary>
Often referred to as a PR, it is a notification you send to a repository on GitHub that you want *them* to pull your changes from your branch and merge them into one of their branches. This can happen between different forks of the same repository, or even different branches within a single repository. GitHub provides a set of tools on the website associated with pull requests that help with discussion, testing, updating etc. There are a couple of situations you might use a pull request:
* You don't have write access to the repository you want your changes in. Therefore you are asking the owners of that repository to pull your changes into their repository from yours, instead of you pushing them. They can review your changes and decide if they are good as they are, or need further work.
* You want to get feedback on your changes before they end up in the main branch. This is normal when you are working on features in a feature branch and you want to get someone else to review those changes before they go to the stable master branch.
</details>

## Collaboration:
To collaborate easily on specific features works best when you are a added as a collaborator on the main repository (see [[Developer Setup]] for details).

## Summary
The normal workflow for a new feature or a chunk of work is:  
1. Make sure you are up to date with latest changes (fast forward/merge main repository branch to your local branch)
2. Make a new branch for your changes
3. Work in the new branch:
    1. Committing locally regularly
    2. Make sure you don't go too far out of sync with the main repository
4. Once you are happy with your changes make a pull request to the main repository from your branch.
