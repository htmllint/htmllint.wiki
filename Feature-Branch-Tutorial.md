## TL;DR

I've decided to include some example commands at the top of this tutorial, in case you are really lazy or just need a refresher:

```sh
# you get an idea for a feature named nnnn (or want to work on feature XXX)
$ git checkout -b feature/XXX-nnnn
# you hack some stuff together, write tests (get some coverage dude)
# now you've got some changes you want to keep:
$ git add --all # adds all of the changes you've made
$ git add the-file-that-changed.js # add changes you made to a certain file
$ git status # prints all of the changes that are in the current working tree
$ git commit -m "the commit message" # add the changes to the git history
$ git push origin feature/XXX-nnnn
# eventually, the feature is complete and it is time to integrate
$ git rebase master # play your changes on the most recent version of master
# NOTE: you might have to pull the most recent changes on master before rebasing...
$ git checkout master
$ git merge feature/XXX-nnnn # hopefully this does a fast forward
# if there are merge errors, resolve them (link will be provided explaining this)
$ git push master # push the new changes to master
```

## Why?

The point of having a feature branch model is simple. Feature branches allow developers to have their own space to hack on and develop a feature in isolation. This has some benefits (and drawbacks). The main benefits:

* you don't have to constantly worry about other people breaking your code as you develop a feature
* the commit history will make a lot more sense (instead of someone's random commit on one module being in the middle of your commits, it'll be below or after your commits, depending on who merges into master first)
* branches are light weight, it doesn't cost you much to make them

However, developing in isolation can be dangerous if you do it for too long. Your code could get very behind others, so it might be useful to do a test integration every now and then (do a git rebase).

The mechanics of feature branches are important, but I figure I would take a bit of time to explain how they should be used. Taking from the [agile manifesto](http://agilemanifesto.org/), it's important not to get lose in this structure of making feature branches and integrating your work sets into the master branch. Remember that you have a team, it's important to discuss changes with them. This doesn't necessarily mean you need to discuss every change before you make them, but if you find yourself never making any meaningful interactions with your team then you are doing it wrong.

## Useful resources

The idea of feature branches is not new, [this illustration from github](https://guides.github.com/introduction/flow/index.html) is worth taking a look at if you aren't familiar with git. If you want to dive deeper, take a look at [Pro Git](http://git-scm.com/book).