## Bugs

Converting from zero source into length one destination will not update the destination.

Work around is to provide a length two destination.

It is technically possibly to create machine code where the first operand is a literal. This will most likely result in undefined behaviour.