All of us had spent some time from our life to generate rsa key pair and add the public one onto your github account profile.

Probably most of you think that you just waste your time. but let me show you that you have much more time in future.

There is a link for cloning right above the file list on the webpage of our repository:
https://github.com/alliance119/assets-db
There is "https" label near it.
This is the public link and everyone may clone our repo. But noone except of members of alliance119 can add anything to our repo. But even in case someone of us will try to push something to our repo he'll be prompted to enter username and password. This is very annoying.

Fortunately there is a way how to avoid it. We may use our rsa keys to authenticate ourselves.
Lets try to do this:
First lets clone the repo to your workstation.
to do so open your terminal (I'm using guake (`sudo apt-get install guake`)) and navigate to the root of your home folder:

`cd ~`

then create a directory for your projects

`mkdir projects`

open the repo page in your browser (here is a link [https://github.com/alliance119/assets-db](https://github.com/alliance119/assets-db))

click on a dropdown menu with https on it (find it next to "New file" and "Find file" ) 

And select ssh (clone with ssh key...)

copy the link from here

back to your terminal and enter:

`git clone git@github.com:alliance119/assets-db.git`

then list your project directory:

`ls -al ~/projects/`

there is an assets-db folder inside of it. Navigate to the folder

`cd ~/projects/assets-db`

create a branch from master by entering (here and further swap <firstname>-<lastname> with your own first and last name):

`git checkout -b <firstname>-<lastname>-test-branch`

create a test file:

`echo <firstname> <lastname> first file in the repo > firstfile.txt`

add it to stage:

`git add firstfile.txt`

and commit the changes to your branch:

`git commit -m "<firstname> <lastname> first commit"`

then push your branch to the repo (notice that git does not request any password):

`git push origin <firstname>-<lastname>-test-branch`

Navigate to the branches list webpage in your browser using this link [https://github.com/alliance119/assets-db/branches](https://github.com/alliance119/assets-db/branches) and find your branch here. Anyone may pull your branch from here now.

Try to pull someones branch to your repo (use mine one for example). Return to your terminal window and enter:

`git checkout vitalii-ielakov-test-branch`

then review the firstfile.txt by running:

`cat firstfile.txt`

You have to get the following output:

`vitalii ielakov first file in the repo`

That's it for now. Learn git on codeacademy [https://www.codecademy.com/es/learn/learn-git](https://www.codecademy.com/es/learn/learn-git).