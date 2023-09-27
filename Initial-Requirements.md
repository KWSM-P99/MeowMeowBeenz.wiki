# Functional

## System
- **Create-Modify-Delete Bonuses** - As an officer I need to be able to create, modify, and delete different kinds of bonuses so that they can be quickly applied to events. 
```*Examples of this include the level 60 bonus in sky or the Cleric bonus in ToV and other places. Please discuss.```

- **Create-Modify-Delete Event Template** - As an officer I need to be able to create, modify and delete different Event Templates so that I can quickly create individual events.
*Examples would be the creation of a VS event worth 6 mmbz.
```*Event Templates can have Bonuses which are automatically applied to individual events.```

- **Create-Modify-Delete Adjustment Template** - As an officer I need to be able to create, modify, and delete different Adjustment Templates so that I can quickly create types of tasks members can complete for rewards so that we can programmatically control and audit the adjustment system.
```*This may not strictly be necessary. Adjustments could just require a note for reasoning.```

- **Check MMB** - As a member, I need to be able to look up the current and lifetime MMBz of both myself and others so that I can efficiently use and audit the system.

- **Check Alts** - As a member I need to be able to look up the characters associated with a particular user so that I can use the system when necessary to determine identity.
```*This should show the account name to discord id link.```

- **Manage my Characters** - As a member, I need to be able to add and modify the status of characters for my own MMBz account.

- **Manage others Characters** - As an officer, I need the ability to add and modify the status of everyone's characters so that I can help administrate the system in an efficient fashion.

- **Item History** - As a member I need to be able to see the historical information for an item so that I can see important information about that item.
```*How many have dropped?```
```*Who spent on the item and how much?```

- **User Item History** - As a member I need to be able to look up what other users have spent their MMBz on so that I can be fully informed and help audit the system.

- **Item Recent History** - As a member, I need to be able to see the most recent MMBz spends from myself and others.

## Bidding
- **Guild Chat Bid** - As a member I need to be able to bid from guild chat so that all of my focus can remain on raiding.

- **Discord Bid** - As a member I need to be able to bid from discord so that if I am loading in-between characters I can still bid for items.

- **Bid from another Character** - As a member, I need the ability to bid from guild chat while I am on a character that is not associated with my MMBz account so that I can still make bids even if I am on something like a guild bot.

- **Officer on behalf of Member Bid** - As an officer I need to be able to bid for a member on an item in case of unforeseeable circumstances so that the system can be flexible and meet the needs of its users.

- **Modify Bid** - As a member I need the ability to modify my bid before it is awarded in case I made a typo or changed my mind.

- **Verify Bids** - As an officer, I need the system to automatically verify that bids are legal so that someone cannot bid more MMBz than they currently have.
```*Basic verification only. Checking for Restricted/Unrestricted etc would not allow the system to be as flexible to rule changes.```
```*Perhaps it needs to only verify the winner. I think that it depends on the outcome of the open bidding discussion.```

- **Monitor Bids** - As a member I need to be able to monitor current bids from discord so that I can know if I need to stick around until bids are complete or not. 
```*This is open bidding not closed bidding as currently used by kwsm. Please debate as it would require a rule change.```

- **Declare Winner** - As an officer I need to be able to end bidding and see who won an item so that I can efficiently complete item bidding.
```*Does this need to be an officer only? Could it not be a member running this? Please debate```

- **Declare Next Winner** - As an officer I need to be able to remove a winner from a completed bid in case of a problem and award it to the next highest bidder so that we don't charge people for items they did not get.

- **Declare Arbitrary Winner** - As an officer I need to be able to declare an arbitrary winner from a completed bid in case of unforeseen circumstances so that the system is flexible enough to meet our needs at all times.

- **Winner Receipt** - As a member I want to be able to have the system notify me when I have won an item so that I can see what raid it was from, and how much I was actually charged.

- **Manual Bids** - As an officer, I need the ability to take bids via tells in game and declare a winner from them so that we can always have a manual process in case of technical problems.

## Events
- **Add Event** - As a member I need to be able to add, modify and delete an open an event so that I can quickly and efficiently create the necessary structures for people to be able to bid on items and earn MMBz.
```*Possibly create events from guild chat. Please Discuss.```
```*Members or officers?```
```*Modify and Delete should maybe be restricted to officers and the creator or the event?```

- **Add-Remove Attendance** - As a member, I need to be able add or remove an attendance taken directly from an EQ log file and add it to an existing event so that everyone can identify changes that need to be made while the event is fresh.
What if I forgot to get a log and compiled a list of names manually? Can we process that?

- **Quick Check Attendance** - As a member I need the ability to quickly determine if myself or someone else was captured in the uploaded attendance so that I can modify the event if necessary.

- **Member Modify Event** - As a member I need to be able to add myself to an event, remove myself from an event, and swap myself for another member or bot so that the system accurately reflects who was playing characters at an event instead of what characters were used.

- **Officer Modify Event** - As an officer I need to be able to add others to an event, remove others from an event, and swap others at an event so I can quickly and efficiently administer the system.

- **Audit Event Modifications** - As a member I need to be able to see a log of changes to events so that I can audit those changes and ensure honesty in the system.

- **Audit Meta Modifications** - As a member I need to be able to see a list of the most recently modified events so that nobody can edit old events without being transparent.
*Perhaps there is a better way of doing this but its intended to catch the abuse case of adding yourself to old events so nobody notices.

- **Duplicate Alt Detection** - As an officer, I need the system to automatically detect and note when a user has more than one character at an event to prevent one user from getting MMBz for both characters.

- **Duplicate Name Detection** - As an Administrator of the system, I need the system to automatically detect duplicate attendees to events so that the system does not give the same person double MMBz for the same event.

- **Manually Apply Bonuses** - As an officer, I need to be able to apply premade bonuses to an event so that I can efficiently complete events instead of doing adjustments by hand.
```*Automatic Bonuses are applied with the use of Event Templates.```
```*This is intended for one off use. Think of an award for an efficient Growth clear.```

- **Close Event** - As an officer I need to be able to close an event so that members can no longer continue to make modifications to it.
*Officers should still be able to modify old events

- **Automatically Close Event** - After a certain amount of time an event should close on its own so that officers do not have to manually close all events

- **View Event History** - As a member I need to be able to view the chronological order events and to filter them in useful ways so that I can find specific events and examine historical data.

- **View Event KPI** - As a member I need to be able to view important metrics about raids so that I can make data driven decisions.
```*This includes things like class composition and MMBz spent at the event divided by MMBz earned at that event.```
```*The specific KPI we want to look at will require further discussion.```

- **View Meta Event KPI** - As a member I need to be able to view important KPI information over time so that I can identify trends and make less arbitrary data driven decisions.


## Adjustments
- **Add Adjustment** - As a member, I need to be able to add, modify, and delete my own adjustments before they are processed so that I can complete tasks that are not associated with events.
```*We need to discuss how long an adjustment will take to be processed so that people can't add adjustments to win bids.```

- **Audit Adjustments** - As a member, I need to be able to see and review adjustments in different ways so that I can ensure the honesty and integrity of the adjustment system and the mmbz system as a whole.

- **Pause Adjustments** - As an officer I need the ability to pause adjustments for an event like a draft so that people cannot abuse the system to jump ahead of their competitors at the last minute.

- **Spend Adjustment** - As an officer I need to be able to apply spend adjustments to members that take away some or all of a user's MMBz so that I can apply negative MMBz corrections that are not associated with events.
```*Think of things like punishing a member by docking them beanz.```


# Non-Functional:
- **Usability** - The system should be interacted with in familiar patterns so that everyone can use the system with a minimum of special knowledge about this particular system.

- **Transparency** - To the extent that it’s practical everything about the system should be easily auditable by everyone to ensure honesty from all parties.

- **Security** - The system should be designed with known and anticipated abuse cases in mind so that we can quickly and easily identify fraud.

- **Adaptability** - The system should be designed in a fashion where it is loosely coupled to the DKP rules so that the officers are not constrained in their policy decisions by the logical operation of the system.

- **Reliability** - The system should be designed in such a way that manual operation of the system is always possible so that in the event of a failure, in an automated piece of the system, that function can always be completed manually.
