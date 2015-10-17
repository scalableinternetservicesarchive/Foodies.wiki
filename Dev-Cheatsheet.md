### First time developing
```bash
git clone https://github.com/scalableinternetservices/Foodies.git
cd Foodies
bundle install
rake db:migrate
rake db:reset
```

### Review pull request
You may receive an email about pending pull request. If so, click on the link to go to the pull request. If not, go to https://github.com/scalableinternetservices/Foodies/pulls and find the open pull requests.

* Make sure all checks have passed. If not, the pull request is not ready for review.
* Look at the diff online.
* Checkout the actual code.
```bash
  git checkout some-feature-branch
```
* Try to run the app and test it.
```bash
bundle install
rake db:migrate
rake db:reset
rails server
```
* If you find anything wrong or unclear, please leave a comment.
* If you find everything ok, please "+1" in the comment.

### Develop a new feature
Please don't push directly to master branch. We should create feature branch and create pull request for code review before merging the feature branch into master branch. Please see [Pull request tutorial](https://github.com/yangsu/pull-request-tutorial/blob/master/Readme.md) for detailed instructions.


### Common git commands
```bash
git branch
```
```bash
git log
```
reset local repository to the state of last commit
```bash
git reset --hard HEAD
```
remove local branch
```bash
git branch -D create-basic-mvc
```
### Common rake commands
* run the required migrations until it has reached the specified version
```bash
rake db:migrate VERSION=20080906120000
```
* rollback the last migration
```bash
rake db:rollback
```
* create the database, load the schema and initialize it with the seed data
```bash
rake db:setup
```
* drop the database and set it up again. equivalent to `rake db:drop db:setup`
```bash
rake db:reset
```
* runs the change method for all the migrations that have not yet been run
```bash
rake db:migrate
```

