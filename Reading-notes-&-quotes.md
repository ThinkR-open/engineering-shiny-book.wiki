# Don't make me think, Steve Krug

http://www.sensible.com/dmmt.html

> All kinds of things on a Web page can make us stop and think unnecessarily. Take names, for example. Typical culprits are cute or clever names, marketing-induced names, company-specific names, and unfamiliar technical names.

> As a user, I should never have to devote a millisecond of thought to whether
things are clickable—or not

# The Art of Unix Programming

## Basics of the Unix Philosophy

> To do a new job, build afresh rather than complicate old programs by adding new features.

_Notes: not adding all the rules, just the one that might be useful_

+ Rule of Modularity: Write simple parts connected by clean interfaces.

> The only way to write complex software that won't fall on its face is to hold its global complexity down — to build it out of simple parts connected by well-defined interfaces, so that most problems are local and you can have some hope of upgrading a part without breaking the whole.

+ Rule of Clarity: Clarity is better than cleverness.

> write programs as if the most important communication they do is not to the computer that executes them but to the human beings who will read and maintain the source code in the future (including yourself).

> Good Unix practice also embraces choosing your algorithms and implementations for future maintainability. Buying a small increase in performance with a large increase in the complexity and obscurity of your technique is a bad trade — not merely because complex code is more likely to harbor bugs, but also because complex code will be harder to read for future maintainers.

+ Rule of Composition: Design programs to be connected with other programs.

> it's wise to ask if the tricky interactive parts of your program can be segregated into one piece and the workhorse algorithms into another 

+ Rule of Separation: Separate policy from mechanism; separate interfaces from engines.

> policy and mechanism tend to mutate on different timescales, with policy changing much faster than mechanism

+ Rule of Simplicity: Design for simplicity; add complexity only where you must.



> Rule of Least Surprise: In interface design, always do the least surprising thing.

# Notes on Programming in C, Rob Pike

http://www.lysator.liu.se/c/pikestyle.html

> Bottlenecks occur in surprising places, so don't try to second guess and put in a speed hack until you've proven that's where the bottleneck is.

> Measure. Don't tune for speed until you've measured, and even then don't unless one part of the code overwhelms the rest.

>  Fancy algorithms are buggier than simple ones, and they're much harder to implement.  Use simple algorithms as well as simple data structures.