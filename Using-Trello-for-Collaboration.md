# Introduction
Trello is a web application that offers the users with task boards or Kanban style. It has the tasks/ideas organised into _cards_. Each card is placed inside a list, which categorises the cards based on their current stage of development. Trello is available for use through a web browser, as an Windows app and as an Android app. An existing Google/Gmail account can be used for logging into Trello, without the need for sigining up and registering email id and password separately. When logging into Trello over http://trello.com or through the Trello app, make sure that you select the option _Login with Google_, to save time.

# Development Pipeline
There are 6 stages of development, in the context of this project, GenXYZ. They are:

1. Inbox
2. Open
3. Behaviour definition
4. Implementation
5. Completed
6. To be fixed

+ An item in the list **Inbox**, denotes that the item/task is in the initial stage of proposal/inception. Per-se, it is not yet considered for implementation yet. Any new enhancement or alteration of the software's specification is first posted as an item in the **Inbox** list.

+ An item in the list **Open** denotes that the item/task that was previously in the **Inbox**, is now under consideration for inclusion into the development pipeline. At this stage, the task is discussed by the team and its implementation aspects are planned.

+ An item in the list **Behaviour definition** denotes that the item/task is a code work and at the current stage the test suite for the code, based on its defined behaviour, is being written. It must be noted that a Behaviour Driven Development(BDD) is being followed in this project. This is more or less the same as a Test Driven Development(TDD), which is the common practise in Agile methodologies.

+ An item in the list **Implementation** denotes that the item/task is being currently implemented/being carried out. In case of code work, the item has to originate from the **Open** list, has to pass through the **Behaviour definition** stage, before being passed on to the **Implementation** stage. In case of non-code items/tasks, the card can bypass the **Behaviour definition** stage of the pipeline.

+ An item in the list **Completed** denotes that the item/task has been implemented, and in case of code work, committed to the Git repository.

+ An item in the list **To be fixed** denotes that a completed item/task has a bug and/or is not completing the specification defined. So it needs to be fixed and hence must be opened again.

As said before, each item/task is represented by a _card_ in the list. These cards are color coded to denote the type of the task. For example, if a particular topic is to be learnt, it is a task. A card is created for that task and shown in _Green_ color to denote that the task is a _Learning_ task. In case of code work, the card is shown in _Orange_ color.

The Trello board for this project, GenXYZ, can be found [here](https://trello.com/b/wyjIkyMV/genxyz)