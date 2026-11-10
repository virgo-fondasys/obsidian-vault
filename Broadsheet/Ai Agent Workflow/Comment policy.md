COMMENT POLICY:

  

Do not add comments by default.

  

The code should explain itself through clear naming, structure, and types. Do NOT add comments that merely describe or narrate:

- what a function does

- what a variable contains

- what a config does

- what a condition checks

- what a loop does

- what a value is being assigned

- what the next line of code is doing

- implementation details that are already obvious from the code

  

Before adding a comment, ask:

"Does this comment explain something that cannot reasonably be understood from the code?"

  

If the answer is no, DO NOT add the comment.

  

Only add comments when they provide information that the code itself cannot express, such as:

- why a non-obvious implementation was chosen

- an important constraint or trade-off

- a workaround for a bug or platform limitation

- behaviour required by an external system

- a relevant external specification, ticket, PRD, API, or documentation reference

- context that would otherwise require significant investigation outside the codebase

  

Prefer:

    // Required because the external API rejects requests without this field.

  

Avoid:

    // Add the field to the request.

Prefer:

    // Keep this separate because EditorJS does not support newsletter blocks.

  

Avoid:

    // Create a separate config for EditorJS.

  

Do not add comments simply to make the code look documented. Fewer comments are better than unnecessary comments.

  

When modifying existing code, do not add comments unless they meet the rules above. Do not add explanatory comments to every function, variable, block, or configuration object.