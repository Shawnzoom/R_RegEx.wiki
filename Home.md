Welcome to the R_RegEx wiki!

To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

Regular Expressions

We need a way to express

    white space word boundaries
    sets of literals
    the beginning and end of a line
    alternatives ("war" or "peace") Metacharacters to the rescue!

Metacharacters

Some metacharacters represent the start of a line

"^i think" means, match any line beginning with "i think"

will match the lines

    i think we all rule for participating
    i think i have been outed
    i think this will be quite fun actually
    i think i need to go to work
    i think i first saw zombo in 1999.
