## Time/Place

This meeting is a hybrid teleconference and IRC chat. Anyone is welcome to join. Here is the info:
* Time: 12:00pm Eastern Daylight Time US (UTC-4)
* Dial-in Number: (641) 715-3570
  * Participant Code: 304589#
  * International numbers: [Conference Call Information](https://github.com/Islandora-CLAW/CLAW/wiki/Conference-Call-Information)
  * Web Access: https://www.freeconferencecallhd.com/wp-content/themes/responsive/flashphone/flash-phone.php
* IRC:
  * Join the #pcdm chat room via [Freenode Web IRC](http://webchat.freenode.net/) (enter a unique nick)
  * Or point your IRC client to #pcdm on irc.freenode.net

## Faciliator/Notetaker

* Facilitator: Esmé Cowles
* Notetaker: Joshua Westgard

## Attendees
* Joshua Westgard

## Regrets
* Mark Matienzo (Stanford)
* Nick Ruest (York University)

## Agenda

1. Newspaper modeling: hasMember vs. hasRelatedObject to link from issues to articles
1. Upcoming conferences: critical mass for in-person discussions?
1. Feel free to add additional agenda items

## Minutes

### Present: 
* Esmé Cowles (Princeton)
* Josh Westgard (Maryland)
* Brian Brown (Florida State)
* Betsy Post and Chris Mayo (Boston College)
* Karen Estlund (Penn State)

### Discussion:
1. Newspapers in PCDM
    - Specifically question of articles as members of issues
    - This has been a problem for a long time because different institutions have very different data and goals
    - Problem is similar to chapters in a book:
        - Model as a single node with hash URI resources
        - Directly contained under the parent resource
        - Triggers Fedora bug where lots of members becomes resource intensive
    - Another aspect of this question is using IIIf ranges to model articles
        - Ranges can also be used to describe a section of a canvas
        - Dealing with ALTO files: translate to annotation list with the coordinates inside
        - See also https://docs.google.com/document/d/1di1uYGau_ABUPmhnOcd8KH5yZyHS1sDbiZrp5aTpx5M/edit#heading=h.kfv3z82p5jmm
    - One could model newspaper data in IIIf only and be done
    - One could, alternatively, model in PCDM and map that to IIIf
1. Conferences:
    - Would it be useful to have a PCDM meetup at upcoming conferences? 
    - Examples of relevant confs are Code4Lib, LDCX, CNI, OR, IIIf
    - Karen E. will create a Google form to solicit feedback/signups
1. How to get more people on these calls?:
    - Remind folks on other calls
    - Some folks are tasked with reporting back for other groups, so raw attendance may not fully reflect the extents of wider interest in the content discussed on these calls
1. Karen E. volunteered to facilitate next month's call.