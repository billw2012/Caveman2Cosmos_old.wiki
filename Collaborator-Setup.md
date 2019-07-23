## Who is this for?
It is for collaborators. This includes anyone with current SVN write access.
If you want to contribute you can either ask for collaborator status via the [forums](https://forums.civfanatics.com/forums/civ4-caveman-2-cosmos.449//) or [discord](https://discord.gg/YC6muzx) then follow this guide, or follow the [[Contributor Guide]] instead.

If you just want to get the latest version of the mod without contributing then please see [[User Setup]].

## Caveats
This is an experimental git repository (for evaluation purposes) and subject to change in the future, if and when it moves from experimental to production. e.g. It is currently hosted on a personal account, it would move to an organisational account for shared ownership. This wouldn't cause much disruption for existing collaborators, only some simple configuration changes would be required to retarget your local repository at the newly minted official one.

## Introduction
A quick summary of the steps for people already familiar with git:
> 1. Get added as a collaborator. This means post your Github username on the [forums](https://forums.civfanatics.com/forums/civ4-caveman-2-cosmos.449//) or the [discord #dev-talk](https://discord.gg/YC6muzx) channel (@billw for a quicker response).
> 2. Install your favourite git client (GitKraken is the recommended one for collaborators).
> 3. Register your client with GitHub (this is built in for GitKraken), and you should be able to pull and push from the main repository.

## Detailed Instructions
The process below should take 5 to 10 minutes (not including time downloading stuff) if you are new to it, less if you are already familiar.

### 1. Create a GitHub account if you don't have one already: https://github.com/join
### 2. Get added as a collaborator to the main repository. 
> Post your GitHub username (not password obviously!) on the [forums](https://forums.civfanatics.com/forums/civ4-caveman-2-cosmos.449//) or the [discord #dev-talk](https://discord.gg/YC6muzx) channel (@billw for a quicker response).
### 3. Download and install GitKraken.
> This is the recommended client for collaborators, as it provides a good combination of ease of use and power. It has direct GitHub integration so setup is simple to do. If you want to use another client that is fine, but the guide will not cover it! The [[Contributor Guide]] covers GitHub Desktop so you can find more information about that client there.
> ![image](https://user-images.githubusercontent.com/1453936/61590889-d6f09780-abb6-11e9-86b5-32d8a935ca61.png)
>
> > #### Special note about TortoiseGit:  
> > This is a Windows explorer integration based on TortoiseSVN. Although you might be tempted to use this based on your previous experience of TortoiseSVN I would recommend you try GitKraken first (or perhaps as well as; you can use multiple clients without a problem).  
> > Git is fundamentally different in nature to SVN, and that is reflected in the design of its bespoke tools (i.e. those that are made specifically for Git rather than to replicate the experience of another version control system). If you do not have experience with git, using this as your first introduction to it will likely make it more painful to learn, not less, as the bespoke tools make Git specific workflows trivial.  
> > I would recommend this only after you are familiar with how Git works, and still would prefer an explorer integration type experience.  
> > However you can take this with a grain of salt as I have not used this tool, only the SVN equivalent. If you know better please update this wiki with more accurate information!

### 4. Run GitKraken and sign in
>1. Click the "Sign in with GitHub" button on the "Welcome to GitKraken" page. If it doesn't show up there should be a "10 Days to Activate" button in the bottom left of the window, click that.
>2. A web browser window should open (at https://api.gitkraken.com/oauth/github/...) with a green "Continue authorization" button on it. Click the button!
>4. If it shows the GitHub.com sign in screen then you should sign in.
>5. Once you sign in you will get redirected to a page to allow you to Authorize GitKraken. Click the green button to do so ("Authorize Axosoft"), allowing GitKraken to interact directly with your GitHub.com repositories.
>6. You should be redirected to a page confirming that you successfully authorized GitKraken for GitHub. 
>7. You can go back to GitKraken now, it should have automatically progressed to "Set Up Your Profile". Fill this in (Name and Email will be what appears on your GitHub commits themselves), you can use the same details as you used on GitHub.com.
>8. After that you get EULA checkbox. You should definitely totally read the EULA ;) before clicking the checkbox and the I Agree button. Like what sort of person wouldn't do that?
>9. Then they try and sell you stuff, but too bad for them they already made the free version awesome! So click the "Not now, thanks" button. Don't worry it won't ask again.

### 5. Now you should be at the GitKraken main screen. Next we can clone the main repository to your local machine:
>1. On the main screen (on the `New Tab` page) on the left there should be a button `Clone a repo`, click it.
>2. On the dialog you should see `GitHub.com` listed as the second option in the `Clone source` list, select it.
>3. Now you should see your repositories listed on the right under your user name, including `Caveman2Cosmos`, select it.
>4. Now choose where to clone to (a local directory you want the repository to be): click the blue `Browse` button and select a location. Note: You are selecting the *parent* directory under which the repository directory will be added. This means if you select `My Documents`, the repository will be in `My Documents\Caveman2Cosmos`. So if you want to clone directly to your `Mods` folder then just select the `Mods` folder itself, not a subdirectory.
>5. Once you selected `Where to clone to` and the `Repository to clone` as above, the green "Clone the repo!" button should become enabled. Click it!
>6. You should see a progress bar as it clones the repository to your machine. 
>7. Once it is done click the green "Open Now" button at the top of the window and it will take you to the repository.  
>
>The initial clone is 3GB or so at the time of writing, which takes about 5 minutes to clone on a 60 Mbps internet connection.  
>Once the clone is finished you have a full _copy_ of the main repository on your machine, including all history and branches.
>
>To easily access the repository folder from GitKraken use the `File` menu >  `Open in File Manager (Alt+O)` (this tends to open the Explorer window but not switch to it automatically, so check your taskbar or Alt+Tab to it).

### 6. The final step before the repository will run in game is to generate the FPK files:
>1. Run the batch file `Tools\PackFPK.bat`.
>2. It will generate the FPK files, which takes about 30 seconds on an SSD.
>3. If you want to confirm they were properly generated, check that there are a number of C2Cn.FPK (where n is a number from 0) files in the Assets directory. As of writing there are 4 of them.
>If you cloned directly into your `Mods` folder then the mod should now run, if you cloned outside your `Mods` folder you will need to copy to it. This is in process of being automated.

### What next?
See the [[Introduction to Git (for collaborators)]].
