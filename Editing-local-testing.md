
# A method for local testing and updating GitHub wiki pages


These few steps that can be used to update a git hub wiki, in this case **TheLab.ms** wiki pages.

If you are familiar with git and github and are used to working with git repository's you will notice a
slight difference in work flow for this effort. One cannot create a **normal** git pull request for a wiki
update, it was not designed that way.

The following will step you through a way to test your wiki changes in your own private wiki
environment first before updating the target wiki. Note you can also make minor changes on the wiki
pages themselves but image uploads are problematic. See the note below regarding image updates.

For this example we want to update the wiki found at: https://github.com/TheLab-ms/wiki

Our git hub test repository will be **https://github.com/your_github_id/wiki_test_repo.git**

Substitute “your_github_id” with your git hub account name.
The testing wiki is referred to as **https://github.com/your_github_id/wiki_test_repo.wiki.git** when running git commands.

The basic steps
* create a normal test repository with wiki enabled
* clone the target wiki to your local machine. (you need not clone the containing repository)
* add your test wiki (which is a part of your newly created repository) as a remote to the cloned git config
* make changes locally
* push those changes to your test wiki
* verify changes on your test wiki
* if happy push to the “real” wiki



**NOTE:** It's not obvious but you do need to add “.wiki” to the containing repository name when cloning
the wiki. It like its hidden.
1. Create a test repository under your own account on GitHub
   - For this exercise let's call the repository **_wiki_test_repo_**
2. The your new repository access must be public in order for the wiki tab to be present
   - If you do not see the wiki tab on your newly created report you must change the repository visibility to public and enable the wiki setting in the
repository settings page in order to get the wiki tab on the repository main page.
3. Click on the Wiki tab.
   - **IMPORTANT** You must create a first basic dummy page
     - click **Create the first page** and save the page. This initializes the hidden .wiki.git
repository on your test repository.
4. Clone the original/real repository's “wiki” locally on your computer
   - On your local machine create a directory to contain the repository, change into it and clone the wiki repo you want to update.
```
mkdir my_copy_of_wiki
cd my_copy_of_wiki
git clone https://github.com/TheLab-ms/wiki.wiki.git
```
- When the clone finishes
```
cd wiki.wiki
```
   - You should see a bunch of wiki files, if not then the clone was not successful, make sure you've added the .wiki to the repository name.
5. Add your newly created testing repository wiki as a new remote destination in the clone, for this example my remote name tag is _**mytest**_.
   - Before running the remote add command, in the “wiki.wiki” directory look at the git config file content. Enter
```:
type .git\config
```
   - You should see:

```
[core]
repositoryformatversion = 0
filemode = false
bare = false
logallrefupdates = true
symlinks = false
ignorecase = true
[remote "origin"]
url = https://github.com/TheLab-ms/wiki.wiki.git
fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
remote = origin
merge = refs/heads/master
```

6. run the add command
```
git remote add mytest https://github.com/your_github_id/wiki_test_repo.wiki.git
```
  - I'm working on a usb stick, so I do get this error, if you do just run the command as suggested
```
fatal: detected dubious ownership in repository at
'F:/TheLabms/Lab_Github/wiki_test_repo/wiki.wiki'
'F:/TheLabms/Lab_Github/wiki_test_repo/wiki.wiki' is on a file system that does not record
ownershipTo add an exception for this directory,
call:
git config --global --add safe.directory
F:/TheLabms/Lab_Github/wiki_test_repo/wiki.wiki
```

7. re-run the add command
```
git remote add mytest https://github.com/your_github_id/wiki_test_repo.wiki.git
```
8. After running the add command, highlighted text seen below should have been added
```
type .git\config
```

```
[core]
repositoryformatversion = 0
filemode = false
bare = false
logallrefupdates = true
symlinks = false
ignorecase = true
[remote "origin"]
url = https://github.com/TheLab-ms/wiki.wiki.git
fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
remote = origin
merge = refs/heads/master
```
you should see the following was added
```
[remote "mytest"]
url = https://github.com/your_github_id/wiki_test_repo.wiki.git
fetch = +refs/heads/*:refs/remotes/mytest/*
```

9. Force-push the original wiki data “master” branch into your new test repository wiki _** mytest**_ (that's “dashdashforce” not a single dash, nor spaces between dash and force)
```
git push --force mytest master
```
10. Update your local computer's copy of the wiki
    - update your local machines files in the repository
    - add/change files
    - stage the changes:
```
   git add xyz.md
   git add media/images/ryobi.png
```
3. commit changes:
```
git commit -m “add my changes”
```
4. push to “your” github test repository for testing via its remote tag
```
git push mytest master
```
11. Now you can go to your copy of the wiki in your test repository and verify the changes are as expected before pushing changes to the real, TheLab.ms, wiki repository
12. if changes are to be made repeat step 10, add commit, push to your repository and test
13. Once you are happy with the changes you can push to TheLab wiki repository
```
git push origin master
```
15. You should now see your changes reflected in the “real” target wiki

**NOTE – Adding images:**

Adding/updating images is a peculiar animal. GitHub says you can just drag and drop via the
wiki UI.
 However, the file is put out somewhere in GitHub land where you have no access to
delete it. It takes GitHub system authority to do that.

Its better to put images in a media/images directory, creating it if needed, then refer to them
from within your docs.

For instance after creating a media/images directory and copying in the file named ryobi.png you would have: **media/images/ryobi.png**.
You would refer to it in your doc.md
file as:
```
[[/media/images/ryobi.png|width="100"|Ryobi BDS460 Belt/Disk Sander]]
```
Positioning/centering/sizing is a bit tricky in this environment. So you will need to decide if
the effort is really worth it.
Once the the image has been added you stage and commit as you would any other file.


Oct 27, 2026 Initial version
