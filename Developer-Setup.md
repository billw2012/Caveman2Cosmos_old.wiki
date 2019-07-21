Note: this is for those who want to contribute, if you just want to get the latest version of the mod then please see [[User Setup]].

The process below should take 5 to 10 minutes (not including time downloading stuff) if you are new to it, less if you are already familiar.

### 1. Create a GitHub account if you don't have one already: https://github.com/join
### 2. Either:
>  ### Fork the repository by clicking the Fork button at the top right of this page (https://github.com/billw2012/Caveman2Cosmos).  
>  This gives you your own full copy of the the repository on GitHub that you can access from anywhere.  
>  You can do anything you like with this copy without worrying about effecting anyone else, it is like your own full copy of the SVN server.  
>  Once you have changes that you DO want to put into the main repository you can do that by making pull requests, covered below.  
>  ###  Or Get added as a contributor to the main repository.
>  If you are a main dev (already contributing via SVN) you can ask to be added as a contributor to the main repository directly, in which case you do not need to make your own fork (this simplifies development workflow for you quite a lot). However a fork can still be useful as a sandbox to play with until you are more confident with git. You can both be a contributor AND have your own fork.
### 3. Download and install a git client.  
>There are many to choose from with varying levels of trade off between ease of use and power.  
>Some I can mention from easiest to most powerful are:  
>1. GitHub Desktop - https://desktop.github.com/  
>It is extremely clean and well integrated with GitHub, it is the easiest to get started with, repositories on the GitHub website have a button to open the repository in this program directly.  
>![image](https://user-images.githubusercontent.com/1453936/61590766-b07e2c80-abb5-11e9-8711-62681403298c.png)
>2. GitKraken - https://www.gitkraken.com/  
>Also a very clean interface, but showing more information. This one also integrates with GitHub easily. For me this program is the best balance of simplicity and power (not to mention beauty), and the remainder of the tutorial will be based on it (along with GitHub Desktop).  
>Some killer features of GitKraken:  
>    * An undo button! Almost any operation you do can be undone just by clicking the undo button.
>    * A beautiful branch view that shows changes in all branches and how they relate to each other in an intuitive manner.
>    * Drag and drop UI for branch operations and Pull Requests.
>    * Automatic stashing when required, and stashes appear in the branch view so you can visually keep track of them.  
>
>    ![image](https://user-images.githubusercontent.com/1453936/61590889-d6f09780-abb6-11e9-86b5-32d8a935ca61.png)
>3. TortoiseGit - https://tortoisegit.org/download/  
>This is a Windows explorer integration based on TortoiseSVN. Although you might be tempted to use this based on your previous experience of TortoiseSVN I would recommend you try one of the other options here instead (or perhaps as well as; you can use multiple clients without a problem).  
>Git is fundamentally different in nature to SVN, and that is reflected in the design of its bespoke tools (i.e. those that are made specifically for Git rather than to replicate the experience of another version control systems tools). If you do not have experience with git, using this as your first introduction to it will likely make it more painful to learn, not less, as the bespoke tools make Git specific workflows trivial.  
>I would recommend this only after you are familiar with how Git works, and still would prefer an explorer integration type experience.  
>However you can take this with a grain of salt as I have not used this tool (only the SVN equivalent), this also means I can't write a guide for it either without further research.
>4. SmartGit - https://www.syntevo.com/smartgit/download/  
>The interface is more cluttered than 1 or 2, but certainly this is the most powerful client for inspecting the repository deeply. I find I rarely need the extra power though. I would recommend it only after you are familiar with how Git works.
>5. The command line! I almost never use it (count it on one hand in 5 years). Certainly it allows you to do anything that is possible in git, but it doesn't have a lot of the features for ease of workflow that the GUI clients have.  
### 4. Sign into your client.  
>Both clients should guide you through the process, but I added some steps below just in case.  
>
>If you are using GitHub Desktop:
>1. Click the "Sign in to GitHub.com" link on the Welcome to GitHub Desktop screen.
>2. Click the "Sign in using your browser" link on the next screen, it will open a web browser.
>3. If it shows the GitHub sign in screen then you should sign in.
>4. Once you sign in on the web browser you will get redirected to a page to allow you to Authorize GitHub Desktop. Click the green button to do so, allowing GitHub Desktop to interact directly with your GitHub.com repositories.
>5. Allow the web browser to open the link and you will be directed back to GitHub Desktop (or just tab back to it if this doesn't happen).
>6. GitHub Desktop should progress automatically to the next page "Configure Git". The page describes its purpose. These details do NOT need to match your GitHub.com account, but they can if you want. They should be autofilled with your GitHub.com account name and a one-way autogenerated email address, you can continue with these if you want.
>7. Click past the share usage statistics page (you can uncheck it if you want of course).
>8. Now you should see the "Let's get started!" page.  
>
>If you are using GitKraken:
>1. Click the "Sign in with GitHub" button on the "Welcome to GitKraken" page. If it doesn't show up there should be a "10 Days to Activate" button in the bottom left of the window, click that.
>2. A web browser window should open (at https://api.gitkraken.com/oauth/github/...) with a green "Continue authorization" button on it. Click the button!
>4. If it shows the GitHub.com sign in screen then you should sign in.
>5. Once you sign in you will get redirected to a page to allow you to Authorize GitKraken. Click the green button to do so ("Authorize Axosoft"), allowing GitKraken to interact directly with your GitHub.com repositories.
>6. You should be redirected to a page confirming that you successfully authorized GitKraken for GitHub. 
>7. You can go back to GitKraken now, it should have automatically progressed to "Set Up Your Profile". Fill this in (Name and Email will be what appears on your GitHub commits themselves), you can use the same details as you used on GitHub.com.
>8. After that you get EULA checkbox. You should definitely totally read the EULA ;) before clicking the checkbox and the I Agree button. Like what sort of person wouldn't do that?
>9. Then they try and sell you stuff, but too bad for them they already made the free version awesome! So click the "Not now, thanks" button. Don't worry it won't ask again.

### 5. Now you should be at the main screen of your chosen git client. Next we can clone the fork of the repository you made in step 2 (or main repo if you are a contributor):
>If you are using GitHub Desktop this is trivial, your repositories are already listed on the left:
>1. You should see (name)/Caveman2Cosmos, select it, then click the blue "Clone (name)/Caveman2Cosmos" button that appears below.
>2. This opens a dialog where you can change the local path if you want to. The default is under My Documents\GitHub\Caveman2Cosmos.
>3. Click the Clone button and wait for it to do its thing.  
>
>If you are using GitKraken this is also pretty trivial:
>1. On the main screen (on the New Tab page) on the left there should be a button "Clone a repo", click it.
>2. On the dialog you should see GitHub.com listed as the second option in the Clone source list, select it.
>3. Now you should see your repositories listed on the right under your user name, including Caveman2Cosmos, select it.
>4. Now choose where to clone to (a local directory you want the repository to be): click the blue "Browse" button and select a location. You are selected the *parent* directory under which the repository directory will be added. This means if you select My Documents, the repository will go into My Documents\Caveman2Cosmos. So if you want to clone directly to your Mods folder then just select the Mods folder itself, not a subdirectory.
>5. Once you selected Where to clone to and Respository to clone as above the green "Clone the repo!" button should be enabled, click it!  
>6. You will see a progress bar as it clones the repository to your machine.
>7. Once it is done click the green "Open Now" button at the top of the window and it will take you to the repository.  
>
>The initial clone is 3GB or so at the time of writing which takes about 5 minutes to clone on a 60Mbps connection.  
>Once the clone is finished you have a full copy of the repository on your machine, including all history and branches as of the time you created the fork (or last updated it).
>
>To easily access the repository folder in GitHub Desktop use the `Repository` menu > `Show in Explorer (Ctrl+Shift+F)`, in GitKraken use the `File` menu >  `Open in File Manager (Alt+O)` (both of these tend to open the Explorer window but not switch to it automatically).

### 6. The final step before the repository will run in game is to generate the FPK files:
>1. Run the batch file `Tools\PackFPK.bat`.
>2. It will generate the FPK files, which takes about 30 seconds on an SSD.
>3. If you want to confirm they were properly generated, check that there are a number of C2Cn.FPK (where n is a number from 0) files in the Assets directory. As of writing there are 4 of them.
>The mod should now run.

### What next?
See either [[Introduction to Git (for collaborators)]] if you are registered as a collaborator on the main repository, or [[Introduction to Git]] if you are using a fork.
