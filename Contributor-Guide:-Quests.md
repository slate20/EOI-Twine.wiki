## Guide for Adding Quests in Echoes of Ismia


This guide will walk you through the process of adding new quests to Echoes of Ismia. Each quest needs to be defined in the `$questDB` array and should have a dedicated .tw file in the "Quests" folder.

### Summary
* **Define the Quest:** Add the quest to the $questDB array.
* **Create a Dedicated .tw File:** Include the quest passages (<questname>, <questname>Accept, <questname>_Dialog, <questname>End).
* **Implement the Quest:** Use `<<run questCheck("questTitle")>>` and `<<include "questTitle_Dialog">>` in the relevant passages.

**Step 1**: Define your quest in the `$questDB` array within the `:: Quests` passage found in `quest-db.tw`. This is where you will define the quest title, objectives, and rewards. Here’s an example definition:
```
"DeliveryToInnkeeper": {
        "title": "Delivery To Innkeeper",
        "description": "Deliver the package of goods from the shopkeeper to the innkeeper.",
        "objectives": [
            {"text": "Get the package from the shopkeeper", "completed": false},
            {"text": "Deliver the package to the innkeeper", "completed": false}
        ],
        "location": "Bavenmore Shop",
        "reward": {
            "gold": 5,
            "exp": 5,
            "items": [] // Add item rewards if any
        },
        "status": "not started"
    }
```

<br>

**Step 2**: Create a dedicated `<questname>.tw` file in the "Quests" folder for your new quest. This file will contain all of the passages and logic specific to your quest, but should include at least the following four passages:

1. `:: <questname>`
2. `:: <questname>Accept`
3. `:: <questname>_Dialog`
4. `:: <questname>End`

You can think of the first passage as the introduction to your quest from whoever or whatever is the quest giver, and is the start of where your quest branches off from the main passage.

The second passage is simply used to provide feedback from accepting the quest to the player.

The third passage is where you will set up the dialog options to be included in the main passages the player interacts with.

Lastly, the fourth passage is used for the quest ending. This passage also sets the quest as the subject for the quest resolution in `:: QuestReward`

Here is an example for the DeliveryToInnkeeper.tw file:
```
:: DeliveryToInnkeeper [nobr gen-shop]
<<set _quest to $playerQuests.find(q => q.title === "Delivery To Innkeeper")>>
<br><br>
<<if not _quest>>
    "I need to get this package to the innkeeper. Can you deliver it for me?"
    <br><br>

    <<link "Sure, that doesn't sound too hard.">>
        <<set $questID = "DeliveryToInnkeeper">>
        <<set _newQuest to clone($questDB[$questID])>>
        <<set _newQuest.status to "in progress">>
        <<set $playerQuests.push(_newQuest)>>
        <<goto DeliveryToInnkeeperAccept>>
    <</link>><br>
    [["Sorry, I can't help you right now."|Bavenmore Shop]]
<</if>>
```
```
:: DeliveryToInnkeeperAccept [nobr gen-shop]
<<set _quest to $playerQuests.find(q => q.title === "Delivery To Innkeeper")>>
<br><br>
"Thank you! Please deliver this package to the innkeeper over at the inn. You can keep his payment as a reward."
<br><br>
<<set _quest.objectives[0].completed to true>>
<<run questCheck("Delivery To Innkeeper")>>

[["Go Back"|Bavenmore Shopkeeper]]
```
```
:: DeliveryToInnkeeper_Dialog [nobr]
<<set _quest = $playerQuests.find(q => q.title === "Delivery To Innkeeper")>>
<<set _completedQuest = $completedQuests.find(q => q.title === "Delivery To Innkeeper")>>
<<if _quest>>
    <<switch _quest.status>>
        <<case "complete">>
        <<case "objective1">>
            [[I need to get the package.|DeliveryToInnkeeper]]<br>
        <<case "objective2">>
            <<if passage() == "Bavenmore Innkeeper">>
                [[I have a package from the shopkeeper for you?|DeliveryToInnkeeperEnd]]<br>
            <</if>>
    <</switch>>
<<else>>
    <<if passage() == "Bavenmore Shopkeeper" && !_completedQuest>>
        [[Is there anything I can help you with?|DeliveryToInnkeeper]]<br>
    <</if>>
<</if>>
```
```
:: DeliveryToInnkeeperEnd [nobr wood-inn]
<<set _quest to $playerQuests.find(q => q.title === "Delivery To Innkeeper")>>
<br><br>
"Ah, I have been waiting for this to arrive! Thank you for delivering it. Here is the payment."
<br><br>
<<link "Hand over the package.">>
    <<set $questComplete to "Delivery To Innkeeper">>
    <<goto QuestReward>>
<</link>>
```
<br>

**Step 3: Implement the Quest in the Game World**<br>
To include and implement the quest into the game world (passages the player interacts with), use the following lines in the relevant passages:

`<<run questCheck("QuestTitle")>>`
`<<include "<questname>_Dialog">>`

For example, to update the shopkeeper and innkeeper with quest interactions:
```
:: Bavenmore Shopkeeper [nobr gen-shop] {"position":"17250,7000"}
"Welcome to the Bavenmore Shop!" the shopkeeper bellows. "What can I help you with today?"

<<run questCheck("Delivery To Innkeeper")>>
<<include "DeliveryToInnkeeper_Dialog">>

[["Any tasks I can help with?"|ShopkeeperDeliveryOffer]]
[["Nevermind."|Bavenmore Shop]]
```
```
:: Bavenmore Innkeeper [nobr gen-inn] {"position":"18000,7500"}
"Welcome to the Bavenmore Inn! What can I do for you?"

<<run questCheck("Delivery To Innkeeper")>>
<<include "DeliveryToInnkeeper_Dialog">>

[["Nevermind."|Bavenmore Inn]]
```