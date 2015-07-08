Before we start our development process we should get all necessary source code at one place create a new folder somewhere in your computer to contain all required source code. You can choose any location and name for this folder. For now let's assume that it is "source_container" located at desktop.   ALL these repositories are necessary for working with Protege development environment go through them one by one to get all source code. 

## OWLAPI

Currently Protege use two versions of OWLAPI: 3.5.0 and 3.5.1. Follow these instructions  to get both copies of owlapi:

* run `git clone https://github.com/owlcs/owlapi` in git command line. You should get owlapi folder in your working directory.
* Go to OWLAPI directory using `cd owlapi` command.
* All our source code lies in branch "version3" of owlapi. To use version3 of owlapi run `git checkout version3` in git command line.
* To get version 3.5.0 in your current working directory run `git checkout 7c36925`. Copy this folder to your "source_container" folder and rename it to owlapi0. You should delete `.git`(maybe hidden) folder of owlapi0 inside "source_container".
* To get version 3.5.1 in your current working directory run `git checkout 9c36641`. Copy this folder to your "source_container" folder and rename it to owlapi1. You should delete `.git`(maybe hidden) folder of owlapi1 inside "source_container".

If you are planning to develop some other version of Protege find out on which version of owlapi your Protege depends. You can get required owlapi version by finding out its commit number from [here](https://github.com/owlcs/owlapi/commits/version3, "OWLAPI git commits").
