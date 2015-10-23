# Basic Git Workflow

## Before you start to work on your new feature, do the following: 
	$ git pull		    # local code update from remote server
	$ bundle install	# gem update
	$ rake db:migrate	# database schema update
	$ rake db:reset		# drop old database, generate new database, and input seed data

## Create new feature/branch: 
	$ git branch 		    # check which branch you are on
	$ git checkout master	# if not on master branch, change it by this command
	$ git checkout -b <new-feature-name>	# create new branch 

## Edit target files, then
	$ git diff 				# show your changes
	$ git add <file wanted to update> 	# send to index/staging area
	$ git add --all			# send all files you changed to index
	$ git status			# check what to commit
	$ git commit 			# send changes to local repository 
(You will enter vim, in which you need to provide a task summary as the title and a description including PivotalTracker-id in the format of [Finishes #0000000])
(In vim, push "i" to enter the insert mode, when you are done, press ESC and use ":wq" to save and exit)

## Connect to your local server and test: 
	$ rails s 
	$ git log   # double check your work

## Push your changes to the remote server: 
	$ git push origin <branch-name/your-feature>  # push to remote server
Login Github account and create pull request on Github website

## Delete your pull request:
If pull request is not OK, close it on Github and delete your local branch by using: 
	$ git branch -D <branch-name> 
        ##	
