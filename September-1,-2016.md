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

## Attendees

- Nick Ruest
- Christina Harlow :star: 
- Joshua Westgard
- Simone Sacchi
- Kevin Ford
- Andrew Woods
- Trey Pendragon
- Mark Matienzo
- Julie Hardesty, others from Indiana (Heidi Dowding, Amol Khedkar, William Cowan)
- Adam Wead
- Esmé Cowles
- Melissa Anez
- Stefano Cossu
- Julie Allinson (lurking)
- Karen Estlund
- Bethany Seeger
- Jared Whiklo
- Andrew Woods
- Justin Simpson
- Mike Giarlo
- Steve Van Tuyl (from Oregon State?)

## Agenda

1. Introductions
2. Repeating calls
  - Cleaning out [issues](https://github.com/duraspace/pcdm/issues)
  - Deciding on releases
3. PCDM 2.0 -- \<context=interoperability>
  - [Add a FileSet class](https://github.com/duraspace/pcdm/issues/59)
  - [Remove the Work class from the Works extension](https://github.com/duraspace/pcdm/issues/62)
  - [Stick with RDFS or switch to OWL](https://github.com/duraspace/pcdm/issues/61)
  - [Add AlternateOrder, TopRange and Range classes](https://github.com/duraspace/pcdm/issues/60)
  - [Replace pcdm:hasMember with ore:aggregates?](https://github.com/duraspace/pcdm/issues/63)
  - [The ontology should express inverseOf for its relationships](https://github.com/duraspace/pcdm/issues/66)

  \</context>
4. ...feel free to add additional agenda items

## Minutes

###1. Introductions
- Kept brief due to number of attendees.

###2a. Repeating calls: Frequency? What time?

- **Time**: Andrew: This time right now? Thursdays at Noon EST
    - Andrew: Worth re-doodling? or this time works?
    - With amount of folks, just say its a good time
    - Clarification: First thursday of the month - Agreed.
- **Frequency**: Andrew: Monthly (i.e. first Thursday of each month) came up on GitHub issues
    - Andrew: Number of folks agreed with Monthly there
    - Karen: allows time to discuss issues online and with community
- **Next call:** October 6th at Noon eastern
    - ??: This is the week of HydraConnect. Falls in middle of lunch slot
    - Mike: Suspect few folks could make it, should be okay
    - Andrew: yes, maybe it can be an opportunity that during Hydraconnect, during lunch, for new/other folks to join a PCDM tech call
- **Scope of these calls:** Stefano: What is the scope of this call? Rolling out 2.0?
    - Karen: getting folks together to discuss any issues
    - Andrew, others: agree
    - Stefano: so ongoing telephone call about current issues, not related to any specific release or topic. Just PCDM Tech.
    - Karen: Yes
    - Nick: Community-driven call, folks can add items to agenda as see fit, rotate folks chairing the call, taking notes, and work through issues

###2b. Topics, cleaning out issues for calls == Became, Interoperability Discussion

- Nick: So we'll just covers topics, the scope discussion above. Lots of stuff to discuss for 2.0
- Andrew: Highlighting idea of interoperability: 
    - Remembering a goal of interoperability, thinking about 2 different systems using PCDM ontologies and could you put your system on top of another PCDM repository and make sense out of what you see there.
    - Haven’t decided what level of interoperability makes sense for this discussion, this is critical for being factor for driving decisions on granular issues.
    - ??: need to remember PCDM and model interoperability, remember the general framework for the interoperability, but also the ontology being interoperable is important in itself.
- Nick: For Islandora, discussion point has been what does interoperability mean? This is being about to publish and consume PCDM graphs, but then what is compliance, and how do you determine that?
    - Andrew: and what do you mean by consume
    - Nick: Say another repository is publishing PCDM name graphs, and Islandora is consuming it, what is constructive consumption?
    - Karen: On the question of the interoperability of PCDM, early on in the PCDM work, is was about the interoperability of sharing code. We'd know that it is successful if we can share code, not just objects. There is ORE out there already for sharing objects. The originating concern was that there are people developing great tools, but folks couldn't share code between similar projects.
        - However, now, the scope, rhetoric, methodology has changed a bit.
        - We should think about this a bit more.
    - Stefano?: Can you give an example of the code you're referring to?
        - Karen: In Hydra-Works days, thinking that Penn State, Oregon, Princeton are all ingesting books, writing code to view books, why do we all need different code to do this?
        - From that, it went to looking at data models, as it was causing a problem.
        - At this point, the Hydra-Works folks realized this work was close to what Islandora, Fedora was doing, so the question became how can we unify that?
        - Interoperability success here - from an admin perspective - is not to redo another interoperability vocabulary, but to have some wins with data and code sharing, and benefit among repo systems.
        - Stefano: Thinking here also about multi-tenant repositories, backends attached to multiple Hydra heads, Islandora, other. Agreement on data structure is important to ensure this can work.
        - Karen: it does veer the definition in some ways. We need to get straight what we want to achieve from this, this is important.
    - Esmé: There are a few options here, some are harder than others.
        - If Islandora and Hydra are both using Fedora, you want to be able to swap systems and get the same things.
        - Or if you’re describing the same things, you can serialize them and have the same graph.
        - We want to get close to this so tools can work from more than 1 data source, more than 1 application.
    - ?? : Basic data structures in PCDM is needed, so we can have agreement on a minimum common denominator for data structures shared across applications. To not get lost in details, this is a good starting point.
- Mike: So we’re hearing: interoperability is agreement on data structures, but 2 perspectives:
    - 1. interop is different systems working with same stores
    - 2. data structure for api for ingest / export
- Karen: A hesitation I have on some recent discussions is that we are trying to recreate ORE.
- Trey: Hears 3 perspectives:
    - 1. Mike’s number 1, but Islandora is maybe going in diff arch system so possibly not reasonable;
    - 2. Can look at graph and understand what we’re going for, which is useful;
    - 3. If I build a book, and give you a book, you get a book;
    - Which of those pieces of interoperability are we interested in?
- Nick: Number 2. (few others agree). Possibly the only way we can do this.
    - Mike: can you say more about that?
    - Nick: Back to named graphs. Swapping Fedora between Hydra/Islandora could be difficult
        - But publishing, consuming a graph is a possibility
    - Stefano?: different systems managing things in different ways, using different vocabs, but can comply to something core, that’s a goal. Not about necessarily publication itself, but understanding the graph
- Trey: If we have a core model, but not anything about how to generate the structure. We don’t get further into interoperability with that?
    - Julie: PCDM doesn’t tell us its a book, just a structure.
    - Mike: That might be a further goal down the road
    - Trey: Don’t mean a book necessarily, but an object that has 6 things, and those things are represented somehow. PCDM should hit the mark where I can ingest
    - Jared: To get to that level of interoperability, we need to have a lot more discussions and taking down, tighten down specifications. So with a book object, for example, I know where/how I can go here to get page objects, etc. 
        - Requires a lot more structure in the ontology.
        - Need more discussion on how to do it.
        - That’s a longer term goal.
        - It is possible that knowing a person’s profile, you could ingest their objects, and longer term we can find a way to unify our data model.
        - We don’t want to keep separating our data
- Stefano: We’re closing to agreeing on some basic questions. Such as:
    - Recognizing across the board what is a RWO.
    - How should this RWO be treated? How should the digital content related to this RWO be treated? How is metadata treated? Etc.
    - What is the RWO, what is the digital representation, what is the asset, and where is the descriptive, technical, other metadata found?