# Outcobra Before Beta Meetup 25.07.2017

## Foreword

Only Florian and Mario are present at this meetup. Joel still is on his Asia vacation.

## Agenda Items

- Logo
- Beta Necessities and TODOS
- Exam Ui & Mark Ui - current state
- Remaining Issues

## Logo

TODO FLO

## Beta Necessities and TODOs

Same as in the last Meetup docs.

For the sake of productivity (which we hope to achieve) we will explicitly assign tasks to people.

| ID   | Title                                    | Description/Measure                      | TODO Until     |
| ---- | ---------------------------------------- | ---------------------------------------- | -------------- |
| 1    | Mailbox                                  | afaik (@M4R1KU) @jmesserli finished this already | -              |
| 2    | Description of implemented and planned features | bilingual (german & englisch) @M4R1KU    | 6.8.2017       |
| 3    | Story of the project and devs            | everybody has to write a little text (4-8 sentences) |                |
|      |                                          | one is free what is included in this text plus photo |                |
|      |                                          | @needToRoll will write a a story about the project (bilingual again) |                |
|      |                                          | For those stories we need adequate sites @M4R1KU | 30.7.2017      |
| 4    | Story of the name                        | @needToRoll except some other guy has a fucking great awesome idea (will never ever happen) | 30.7.2017      |
| 5    | Social Media/Marketing Channels          | @M4R1KU                                  | asap           |
|      |                                          | Twitter                                  | (next weekend) |
|      |                                          | Facebook                                 |                |
|      |                                          | Instagram                                |                |
| 6    | Ad Texts                                 | BIT-Apprentices -> @M4R1KU or @jmesserli | 6.8.2017       |
|      |                                          | IET/BMS -> @needToRoll                   |                |
|      |                                          | Eulau/Glarner/Maurer/Walter              |                |
| 7    | Cards                                    | @M4R1KU (Logo is needed)                 |                |
| 8    | Impressum                                | An Impressum is needed for a website in switzerland so we have to write one |                |
| 9    | Missing feature                          | Exam Ui & Marks Ui                       | 4.8.2017       |
|      |                                          | Both Uis must be indepently finished and merged on one branch until sunday 30.7.2017 |                |
|      |                                          | So that we have enough time to combine features |                |
|      |                                          | Feature freeze is 4.8.2017               |                |
| 10   | Terms of use                             | @needToRoll                              | 29.7.2017      |
| 11   | fix build                                | fml and kms @M4R1KU                      | 4.8.2017       |
| 11   | Frontend updating                        | Some/Many frontend deps should be updated (only if enough time) ||               
| 12   | Update backend dependencies              | Look at VersionEye (without Auth0) |Only if there is time|
| 13   | Multi-platform-testing | Test all the features on multiple devices and browsers manually @needToRoll |06.08.2017|
## Exam Ui & Marks Ui - current state

### Exam Ui

#### What we have

- ugly exam list
- create update dialog which does not work actually
- list filtering/searching

#### What's missing

- styling
- fix that dialog
- testing
- linking to Marks Ui

### Marks Ui

#### What we have

- tabbed semester view (needs to be replaced in the future)
- institution -> class -> subject -> markgroups/mark view
- one step nesting of mark groups
- create update for marks and mark groups

#### What is missing

- a good way to move marks between mark groups
- edit of subject weight
- little styling issues are still there

## Remaining Issues

- \#257 Orientation checking is broken -> critical (it breaks multiple browsers) @M4R1KU
- \#252 404 Page -> Important self-explanatory @M4R1KU
- \#242 Task Ui does not scroll -> medium (fix if enough time) @M4R1KU
- \#250 Custom date formats (MomentJS Adapter) -> nice to have but still medium - use a custom adapter from the internet @M4R1KU
- \#222 Delete cascade -> medium @jmesserli
- \#195 Fix dialogs -> little-medium (fix if enough time) @M4R1KU
- \#85 Task Filter Opt-Groups -> nice to have @M4R1KU