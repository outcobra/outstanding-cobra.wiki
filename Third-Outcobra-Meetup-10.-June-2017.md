# 3rd Outcobra Meetup / Planning Meeting

> Date: 10. June 2017
> You can find the original notes [here](https://files.acrobat.com/a/preview/c95306cf-5a24-4cb0-8680-5dcdb5c6cf9f)

[TOC]

# Agenda Items

* Verification of the last meetup's tasks
* Old sprint reduction
* Production Domain
* Future

# Verification of the last meetup's tasks
### Choose License
We are currently not sure which license we should choose. Still TBD

### Caching
Implemented. Still bit broken @needToRoll

### Flex Layout
Done

### Colorpicker
Not on develop yet

### Release Cycle
Currently still release 1.0.0. We are waiting for the frontend update PR to be merged.
TODO @jmesserli

### Backups
We decided to just use an DB-Dump that will be sended to multiple servers nightly.
Probably we will also save an encrypted version of the dump to Dropbox or something similar.
Needs implementation in the close future.

# Sprint Reduction
QA only needs some mere frontend tests which we are kicking for now, since it's not really beneficial in the current state.
Other unresolved issues have been moved to the current Sprint as they will be resolved in there.

# Production Domain
We bought the following domains:
* outcobra.school
* outcobra.cloud

# Marks Ui
We'll implement a solution as wireframed in the following pictures but without the checkboxes on the semester tabs.
![Mobile](https://images.discordapp.net/attachments/279346869598027776/319889746165760010/Doxie_0043_1.png?width=605&height=651)
![Desktop](https://images.discordapp.net/attachments/279346869598027776/319889747197689857/Doxie_0043_2.png?width=746&height=651)

# Exams
The Exam Ui will look similar to the task ui (as described below).
The Exam feature will mostly be developed by @needToRoll

# Tasks Ui
We all agreed that we are not longer happy with the current look of the task ui and decided to do something similar to google inbox with the accordion popout thingy.
![Inbox popout](http://i.imgur.com/LOylvBV.png)
@needToRoll will implement such a component when he's implementing the exam ui. After that the task ui will be updated.

# Future
We are all still motivated to work on this project.
In the next year we will have about 4 months on which we will not be able to work a lot on the project because of exams in the bms and the IPA and IdPA. But these 4 months are mainly in second part of the year (March-June).
Joel will most likely be away for the year after this year (Summer 2018-2019) because of military service.
Florian and Mario will be able to keep the project up and running in this time.

## What do we want? What can we achieve?
We won't be able to target a business client with the achievable features we have planned for the forseeable future so we want focus on our initial idea.
We want to make a user friendly tool for students only.
The first step to this goal is the beta in august.

# Beta
The beta plans can be seen on the last meetup's wiki site.

We discussed some things that are important to have when we start the beta but are not actual features for the product.
* Mailbox (for instance support@outcobra.school) @jmesserli
* Description of implemented and planned features (some thing like a news feed)
* Story of the project and the devs
* Story of the name
* Social Media/Marketing Channels (for instance Twitter)
* Logo @needToRoll

We also gathered some ideas how we could get more beta users for our product.
* BIT-Apprentices
* Cards (With logo, url, short description)

If we are funny enough we could also start something like a bug bounty programm to reward those who find and report bugs to us.
