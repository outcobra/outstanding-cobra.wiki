# 5th Outcobra Meetup / Planning Meeting

> Date: 18. August 2017
>
> You can find the original notes [here](https://files.acrobat.com/a/preview/a5b50cfb-78d2-49d3-bfb4-d02c1c798df9)

[TOC]

# Agenda Items

* Beta
* Auth0
* Dependency updates
* License
* Feature Prio / Sprint Planning

# Beta

## Server

We are getting a new [netcup server](https://www.netcup.de/bestellen/produkt.php?produkt=1765) for the beta. This will be provisioned and set up on saturday.

## Timeline

We aim to have the textual content deployed until tomorrow evening, 2017-08-19. The following day, everything should be ready for release at noon and deployed to beta (nereid) in the evening.

# Auth0

The page will be split into a public and a private part. You will be able to log in to the private part using a newly designed, full-screen login page (this will replace Auth0 Lock).

It will be added to the existing single page app, because the longer texts are dynamically loaded and therefore don't affect the load time of the page greatly.

In the backend, we'll be updating to the new Auth0 API after the current QA sprint (after next weekend).

# Dependency updates

All updates in the backend and frontend will be done during the same sprint as the mentioned sprint in which we'll be doing the Auth0 backend upgrade.

# License

We are going to use the GPL-3.0 license. @jmesserli will do this.

# Feature Prio / Sprint Planning

| Priority | Feature                                  | Business Value |
| -------- | ---------------------------------------- | -------------- |
| 1        | Timetable                                | 10             |
| 2        | Semester / SchoolYear "cloning/linking/etc" + subject re-use | 7              |
| 3        | Drop marks                               | 9              |
| 4        | Active semester chooser                  | 5              |
| 5        | Dashboard                                | 8              |
| 6        | Mark reporting                           | 6              |
| 7        | Data import                              | 7              |
| 8        | Filter & Sorting API                     | 4              |
| 9        | Notifications -> :smartphone:            | 7              |
| 10       | Holidays                                 | 3              |

* Sprint 14 (QA, Beta Prep, Bugfixes): Now until 2017-08-27
* Sprint 15 (Tech. Debt, Beta Bugfixing): 2017-08-27 until 2017-09-10
* Sprint 16 (Timetable): 2017-09-10 until TBD