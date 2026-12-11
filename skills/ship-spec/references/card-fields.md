# Card fields

The tracker doc links a **fields reference** (`clickup-fields.md` beside it). Read it before setting a field. It is the one home for which fields a card gets, how each value is chosen (description, start dates, time estimate, sprint points, tags), the field and option IDs, and the **work date**. This file adds only what this skill brings to it.

Set the fields the reference lists for a card on the first card and on each repo card, and no other field. Never change a card's name: the first card keeps the name it has, and a repo card was named when it was created, as the tracker doc says.

## Where each value comes from

- **Work date:** worked out, as the reference says, from the `current_time` step 1 kept.
- **Description:** on the first card, keep what is there and add the reference's block at the end; where an earlier run added one, replace it.
- **`Project`:** this spec's project. Repo cards take the first card's.
- **`Repository`** and **`Type`:** the Task Card's.
- **`PR Link`:** empty here. The first card's is set when the plan PR opens in step 4; a repo card's when its own PR opens.
- **Time estimate and sprint points:** when the user says a card will have no subtasks, ask for the two values with the step 0 questions.

A field nothing true fills yet, such as `Completed on` until the card is done, stays empty. Tell the user which fields you left empty and why.
