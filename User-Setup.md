## This is a guide for non-contributors who want to get and/or stay up to date with the very latest changes.
Before doing this consider: do you really need the latest? Perhaps one of the official releases or a pre-release would serve you better? Absolute latest might include save breaking changes, general bugs, crashes, etc. If you don't like the sound of that, then please see the [official release thread on the forums](https://forums.civfanatics.com/resources/caveman2cosmos.15324//) for the latest *stable* release. Alternatively if you want to try out newer features, but with a somewhat lower frequency of breaking changes you could try [pre-releases](https://github.com/billw2012/Caveman2Cosmos/releases).
### Yeah I really want latest!
So you really want latest! Cool, please tell us about the bugs and crashes you will probably experience so we can eliminate them!
Some options:
### 1. The easiest way to get the absolute latest is to get the repository zip file:
>1. Go to the main page for the repository (here: https://github.com/billw2012/Caveman2Cosmos)
>2. Click the green "Clone or Download" button and select "Download ZIP". This will give you a zip file containing the absolute latest version of the mod.
>3. Once you unzip this to your Mods folder you need to run the batch file PackFPKs.bat in the Tools directory to build the art content packs. 
>4. You are good to go.
### 2. If you want a way to get new changes more iteratively (i.e. update frequently without having to download a whole zip file again) you can use the git command line client and update script:
>  1. Download and install the git command line client from https://git-scm.com/download/win (leave all settings default)
>  2. Find your Beyond the Sword Mods directory (for steam this is probably at `C:\Program Files (x86)\Steam\steamapps\common\Sid Meier's Civilization IV Beyond the Sword\Beyond the Sword\Mods`)
>  3. Right click the Mods directory and select "Git Bash Here"
>  4. Paste `git clone https://github.com/billw2012/Caveman2Cosmos.git` into the command window that opened and press enter
>  5. Wait for the initial clone to complete, this should create the Caveman2Cosmos directory under the Mods directory and populate it with files
>  6. Run the batch file `Update.bat` in the Tools directory (double click it) - this with pull latest changes and rebuild the art pack files
>
>To update to latest changes from now on just redo step 6.
