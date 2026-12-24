# AskUserQuestion

AskUserQuestion is a pi extension tool that lets the agent pause and ask the user structured multiple-choice questions in the terminal, then returns the user's answers.

## Language

**Question**:
One prompt in an AskUserQuestion call, with a **Question Header**, two to four **Options**, and a single-select or multi-select mode.

**Question Header**:
The short chip label identifying a **Question** in the dialog's tab bar.
_Avoid_: title, tab label, header key

**Option**:
One selectable choice belonging to a **Question**. The dialog adds an "Other..." **Option** automatically, so the agent never supplies one.

**Answer**:
The user's response to a **Question**, resolved as the chosen **Option** labels, the custom "Other..." text, or an empty multi-select response.

**Answer Note**:
Optional free text the user attaches to one **Answer** with `n`, carried in the result's `annotations` field.
_Avoid_: annotation, comment, note

**User Message**:
Optional dialog-level free text the user sends to the agent alongside their **Answers** to steer subsequent work or the next round of **Questions**. Carried in the result's `message` field and absent when unused.
_Avoid_: steer, feedback, prompt, notes
