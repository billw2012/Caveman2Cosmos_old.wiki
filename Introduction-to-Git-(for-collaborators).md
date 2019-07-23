This is written as a guide for current developers using SVN who are registered on the main git repository as collaborators. It presumes you have completed [[Developer Setup]], and will focus on the GitKraken client.
If you are not a registered collaborator on the main repository then you can either request to be one or work on a fork instead (see [[Collaborator Setup]]). See [[Introduction to Git]] page instead of this one if you are a contributor working with a fork.

# I just did the [[Collaborator Setup]], what am I looking at?!
Hopefully you are looking at something like this:  
![image](https://user-images.githubusercontent.com/1453936/61592764-57bb8d80-abcf-11e9-93c5-8cecdcc39f2d.png)  

>For the full documentation of GitKraken you can [see here](https://support.gitkraken.com/start-here/interface//). What I am attempting here is a minimal set of information to help you start working.  

# Quick Start for SVN users

### Running the mod
If you put the repository in your `Mods` folder: just run the appropriate Launch batch file in the `Caveman2Cosmos` directory. If you put it somewhere else then copy it to the `Mods` folder and then run the batch file.

### Branches? Which one?
> For normal tweaks etc. use dev-main. For longer tasks make a new branch (see below for details).  
> ![checkoutbranch](https://user-images.githubusercontent.com/1453936/61749396-98b3cd80-ad9a-11e9-9baa-678754e775ad.gif)

### Updating to latest
> Clicking the `Pull` button will update whatever branch you are in.  
> ![pull](https://user-images.githubusercontent.com/1453936/61748149-78ceda80-ad97-11e9-8ed8-9d188abf91ad.gif)  


### Editing files
> Just edit them, changes will be detected automatically.  
> ![image](https://user-images.githubusercontent.com/1453936/61743487-51731000-ad8d-11e9-9ff2-8e70dcdb136f.png)  
>
> ### Committing changes
> ![commit](https://user-images.githubusercontent.com/1453936/61746327-533fd200-ad93-11e9-8f2c-4910fb228e5b.gif)
>
> #### Before you can Push your changes to the main repository you must Commit them locally.
> 1. Stage the changes you want to commit  
> 2. Add a commit message  
> 3. Click the green `Commit changes...` button  
> Your changes are now committed to your local repository.
>
> #### Pushing changes
> Once they are committed you can click the `Push` button to send them to the main repository.

# Detailed instructions
At the top of the window you can see tabs for each repository you currently have open. In this case it is just the one we care about.  
Below the tabs you can see drop downs for changing repository and branch, followed but buttons for a few of the most commonly used git operations.  
On the left panel you can see details about your repository:
* LOCAL lists the branches you have locally, some of these might be only local to you, some might match remote ones.
* REMOTE lists the connections you have to remote repositories. In our case we only have the connection to the main repository, but you can add other repositories here as well, for instance yours or other peoples forks.
* PULL REQUESTS lists any open pull requests that belong to you.
* TAGS and SUBMODULES aren't important to understand now.

In the middle of the window is the commit history. This will show all commits in all branches in your local repository and how they relate. You should see a few lines forking and joining. These represent various branches, when they were created and when they were merged.
This list also shows you what commit your branches are synced to. Here you can see there is only the master branch and it is synced to the latest commit.

On the right of the window is a contextual details panel. Currently it is showing details on the commit you have selected in the middle panel, it can also show your locally modified files list.

## Keeping up to date!

To update your branch from the main repository you can:
1. Make sure your branch is active (double click it in the LOCAL list), it should be green if it is active.
2. Right click on the branch in the remote that you want to update from and select `Fast-forward <your branch> to <main repository>/<branch>`, e.g. `Fast-forward master to Caveman2Cosmos/master`. If `Fast-foward...` isn't available it indicates your branch has commits that aren't in the branch you want to update from. In this case you instead do `Merge Caveman2Cosmos/<branch> into <your branch>` (or `Rebase ...` if you know what you are doing). This is a branch merge where you will need to resolve any conflicts that arise.

Regarding conflicts, unless you are doing extensive changes conflicts are unlikely. If they do happen you will need to consult with other developers on [the forum](https://forums.civfanatics.com/forums/civ4-caveman-2-cosmos.449/) or [discord](https://discord.gg/YC6muzx).


## I want to do something!
Okay lets do some things!

### Making a branch.

> Wait, making a branch? I just want to do a few changes though!

Yep! Git is all about those branches. You are never working in master (trunk) unless you are a repository collaborator/owner integrating other peoples pull requests (we will get to that later).
So before you start working on something new you should make a branch for it. Luckily it is trivial and instant. There is no cost to making branches with respect to space or time in Git.

![branch](https://user-images.githubusercontent.com/1453936/61748520-512c4200-ad98-11e9-96d3-12375d4e9ebb.gif)  

In GitKraken making a branch can be done by clicking the Branch button on the toolbar, or right clicking on an existing branch and selecting `Create branch here`. You can then type in a name (the usual form is lowercase-with-hyphens), hit enter and you have a branch. GitKraken will automatically switch you to it, keeping your uncommitted changes (which means you can make a branch for changes you already made).

<details><summary>More about your new branch</summary>
Note that you have created a *local* branch. Nobody else will see it until you Push to GitHub. You can create, use, merge and delete branches locally without ever sharing them with anyone else. Having multiple local branches is a common thing. If you want to quickly try something out you can make a branch, try out the thing (say a code change), the when you are done experimenting you commit your changes into that branch and switch back to your original one. If you like the changes you can merge them back, or just discard them and delete the branch totally. All these operations are quick and easy.
</details>

### Modifying files.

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

### Committing changes locally
You can now click on files in the `Unstaged Files` list and see a diff view of your changes. You will note you can discard or stage individual changes within the file here. Alternatively you can just click the green `Stage all changes` button to mark all changes as ready to commit, or the individual `Stage File` button that appears next to the listed files when you mouse over them. 

Once your `Staged Files` list contains the changes you want to commit you can type in a summary and optional description of your changes in the `Commit Message` area at the bottom right, and click the green `Commit changes to ...` button.

Now your changes are safely committed into your current *local* branch, and should show up in the commit list in the middle of the window. You can do this multiple times, without needing to push these changes to a remote repository (e.g. the main repository on GitHub). 

### Pushing changes to GitHub
When you want to share all your locally committed changes with other people you need to push them to a location other people can access them. As you are a collaborator, this just means pushing your branch back to the main repository:

1. Click the Push button in the toolbar. You are done!  

<details><summary>What did I do?</summary>
Push sends all local commits in the currently selected branch to its matching branch in the remote repository. Files that are modified or staged but not committed are NOT sent. Other branches are NOT sent.
</details>

### Getting changes from your branches into the master branch.
Next you want to get these changes into the master branch so they will be in the next release, and other people can try them out. We will do this with a GitHub feature called a pull request.
Simply put this is you saying "take my changes from this branch and put them in that branch". 
<details><summary>Why do this instead of just merging to master?</summary>
A pull request creates a page on github that summarizes your changes, and gives an opportunity for review and comments from other collaborators before the changes are shared with everyone. Once changes are shared via master they can propagate to other streams, and reverting them can be more of a problem.
Normally if a sub group wish to regularly share updates in an on going manner without going through the pull request process they will simply work on the same branch, or take merges directly from each others branches.
</details>

#### Creating a pull request:

![pullrequest](https://user-images.githubusercontent.com/1453936/61749107-d7955380-ad99-11e9-8af0-5ee71c41f5ee.gif)  

1. Right click a local source branch for the PR and select the `Start a pull request to Caveman2Cosmos from Caveman2Cosmos/(branch)` or `Push (branch) and start a pull request` option, this will bring up the `Create Pull Request` dialog.
3. Make sure the `From` and `To` sections are correct. `From` should be `billw2012/Caveman2Cosmos`, `To` should be `billw2012/Caveman2Cosmos`. The branches should be correct already. You can PR from any branch to any branch but normally you will want your branch to the master.
4. Give the request a title and description.
5. Select reviewers. This isn't required, but it is useful if you want your pull request reviewed more quickly by relevant people.
6. Click green `Create Pull Request` button.
7. You can now and you are free to continue working *in another branch*. This bit is important. A pull request always contains the latest changes in the From branch. So if you were to continue working in the same branch locally and then push those new changes they would ALSO become part of the pull request. This is by design, so that you can respond to requests for changes in the pull request easily. If your continuing work relies on the contents of the branch in the PR then you can always merge it locally into another branch, or just create a new branch from it.

<details><summary>More details on pull requests</summary>
Often referred to as a PR, it is a notification you send to a repository on GitHub that you want *them* to pull your changes from your branch and merge them into one of their branches. This can happen between different forks of the same repository, or even different branches within a single repository. GitHub provides a set of tools on the website associated with pull requests that help with discussion, testing, updating etc. There are a couple of situations you might use a pull request:
* You don't have write access to the repository you want your changes in. Therefore you are asking the owners of that repository to pull your changes into their repository from yours, instead of you pushing them. They can review your changes and decide if they are good as they are, or need further work.
* You want to get feedback on your changes before they end up in the main branch. This is normal when you are working on features in a feature branch and you want to get someone else to review those changes before they go to the stable master branch.
</details>

### Collaboration:
To collaborate easily on specific features you can create branches for those features. All people working on the feature can work directly in that branch, regularly syncing it (sync is pull and push together).

## Summary

#### The normal workflow for ongoing development (xml tweaking, new art etc.) This should match the SVN workflow almost (?) identically:
1. Make sure you are in the dev-main branch.
2. Pull latest.
3. Do your work:
    1. Committing locally regularly
    2. Pulling from dev-main regularly
4. Resolve conflicts if they arise.
5. Push your changes back to dev-main

#### The normal workflow for a new feature or a large chunk of work (e.g. an ai improvement, a bug fix, a new building):
1. Make sure you are in the branch you want to base your work on. This could be master or dev-main depending on if you want to keep up to date with ongoing changes or not.
2. Pull latest.
3. Make a new branch for your changes, based on your chosen base branch.
3. Work in the new branch:
    1. Committing locally regularly
    2. Make sure you don't go too far out of sync with master (you can see commits to master in the commit list, and how far behind your branch is).
4. Once you are happy with your changes make a pull request from your branch to master.
