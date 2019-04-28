# Downloading and Installing Qt
I created an account to download and install Qt here: https://login.qt.io/register using their opensource version
I think you need to log in to the installer when you run it using your Qt account information.

# Checkout the Clueless Repository
I recommend going through a github tutorial if you are not familiar.  My instructions below are not sufficient to understand the git workflow, it will just help you download the repository.
## Fork the repository
Navigate here: https://github.com/riggskevinp/CluelessCPP
Towards the top right you should see Watch Star Fork, clicking Fork should copy the repository to your remote github account.

## Clone your remote repository
From the command line in your project folder execute: 'git clone https://github.com/riggskevinp/CluelessCPP.git'
You'll replace riggskevinp with your own github account username
## Add my repository as a remote, not actually necessary but useful
From inside your local repository run: 'git remote add riggs https://github.com/riggskevinp/CluelessCPP.git'
Run: 'git remote -v' to list all remotes.

## Checkout the latest on the development branch
Run: 'git fetch --all'     to bring in the changes from the remotes
Run: 'gitk --all to visualize the branches'
As of right now, the furthest branch should be the add_data_model branch
So run something like: 'git checkout -b origin add_data_model'  This will depend on how your repository is set up, the goal here is to create a local branch of the latest commit.  


# Opening and Configuring a project
Open Qt Creator, you should see the Welcome screen.
Click "Open Project" and navigate to one of the clueless *.pro files
Either CluelessClient/CluelessClient.pro or CluelessServer/CluelessServer.pro
You will need to build and run both separately.

After opening the .pro, you should see a "Configure Project" page.
Valid kits will automatically be shown.  If there are no kits available you may need to make changes to how Qt is installed.  Possibly add components.

If you expand the details of one of the kits, you should see a list with names like Debug, Release and Profile.  I usually uncheck all of the options except Profile.
Additionally, I usually check the option to do a Shadow build, so that I keep the build artifacts separate from the source folder.

After that, you should be able to click Configure Project.  The Clueless applications only depend on Qt so you shouldn't experience any configuration errors if you kit is okay and you should be able to build and run right away.


