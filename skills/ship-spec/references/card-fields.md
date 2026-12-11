# Card fields

The tracker doc links a **fields reference** (`clickup-fields.md` beside it). It decides every card field's value and gives the field and option IDs. Read it before setting a field, and follow it where it says more than this file.

## Work date

The **work date** is the one the fields reference defines, taken from `current_time` in `clickup_get_user`. That time is in the user's timezone; your own clock may not be.

## Every card

Set these on the first card and on each repo card, and no other field. Never change a card's name: the first card keeps the name it has, and a repo card was named when it was created, as the tracker doc says.

- Description: the block the tracker doc gives for a repo card. On the first card, keep what is there and add the block at the end; where an earlier run added one, replace it.
- Custom fields: take their IDs from the fields reference. Call `clickup_get_custom_fields` for the list and the folder only for a field or option it lacks. Then:
  - `Project`: this spec's project. Where the first card already has a value, keep it and give the repo cards the same.
  - `Repository`: the Task Card's repository.
  - `Type`: the Task Card's Type. Where the first card already has a value, keep it. Leave it empty for work the tracker doc gives no Type, such as a hotfix.
  - Start date and `Starting on`: always the same value in both. Keep the card's own: where the two differ, Start date wins; where one is empty, it takes the other's. Where both are empty, the work date.
  - `PR Link`: empty here. The first card's is set when the plan PR opens in step 4; a repo card's when its own PR opens, as the tracker doc says.
  - Any field nothing true fills yet, such as `Completed on` until the card is done: empty. Tell the user which fields you left empty and why.
- Tags: none. Tags go on subtasks.

## Time estimate and sprint points

On a card that will have subtasks, set neither: they go on the subtasks, and ClickUp sums them into the card.

A card with no subtasks, such as a hotfix or a minor change, carries its own. When the user says a card is one, ask for its time estimate and sprint points with the step 0 questions, and set them here, sprint points the way the tracker doc sets them.
