**Instructions for the use of mesacss repository**

Using Git Bash/Git CMD
1. Open Git CMD or Git Bash and change the current working directory to the location where you want the cloned directory to be made.
2. Clone the mesacss repository into your local directory.
   > git clone https://github.com/JGU-MESA/mesacss.git

    Clone a specific Git branch 
   > git clone -b YOUR BRANCH https://github.com/JGU-MESA/mesacss.git

3. Create your own branch and switch to your branch.
   > git branch YOUR BRANCH

   > git checkout YOUR BRANCH
4. * 4.1 Create a folder for your files, naming after the device (e.g. DEVICE).
   * 4.2 Copy all your .opi .js .py .png .gif files to the DEVICE folder.
5. Add file contents to the index and record changes to the repository.
   > git add mesacss/DEVICE/

   > git commit -m "message"   
6. Push commits made on your local branch to the mesacss repository.
   > git push origin YOUR BRANCH

7. Create the mesacss project on your CSS.

Open CSS and right click in the Navigator pane, choose Import -> Choose the import source **general/Existing Projexts into Workspace** -> Select root directory where you put the mesacss project in your PC and check the mesacss project -> Finish

You will see the mesacss project on the Navigator pane. 

8. Everytime when you modify your files, using the Git Bash/Git CMD to commit and push to the remote mesacss repository.

##   Only when you finish a released version, you are allowed to merge to the master branch. If you have a merge conflict, please make use of [git merge strategy](https://github.com/JGU-MESA/mesaepics/wiki/Git-merge-strategy). 

Using CSS
1. Open CSS and right click in the Navigator pane, choose Import -> choose the import source **Git/Projects from Git** -> Clone URI and add the mesacss git repository https://github.com/JGU-MESA/mesacss.git -> choose the branches you want (e.g. master and YOUR BRANCH) -> configure the local storage location for mesacss (e.g. C:\Users\user_name\CSS-Workspaces\Default\mesacss) -> choose the wizard to use for importing projects **Import as general project** -> You will see an Error message "Import Projects : A .project file already exists in directory", please ignore the message and click Cancel. Use the same step 7 of "Using Git Bash/Git CMD" to open the project.
2. Add your files to the mesacss project.
* Right click mesacss and choose Team -> Switch To -> YOUR BRANCH or create YOUR BRANCH. 
* Open the local storage location for mesacss in the Step 1 (e.g. C:\Users\user_name\CSS-Workspaces\Default\mesacss) and create a folder, naming after your device (e.g. DEVICE).
* On CSS right click your .opi .js .py .png .gif files and choose Copy and Paste files to the DEVICE folder.
* Right click DEVICE folder on Navigator pane and choose Team -> Commit -> select files you want to commit and type commit message -> finish one commit.
3. Push commits made on your local branch to the mesaepics repository. Right click the mesacss project and choose Team -> Push Branch.