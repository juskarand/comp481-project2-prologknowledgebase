# COMP480 Mini Project 2: Prolog Knowledge-Base and Reasoning System

This project has three SWI-Prolog knowledge bases. Each uses facts and rules to answer questions and find solutions.

We chose transportation, a library, and a game world because each gives us a different way to use Prolog: finding routes, searching records, and checking quest requirements.

## Domains

**Transportation Network** models illustrative British Columbia road connections. It finds direct and indirect connections, all cycle-safe routes, route distances, shortest routes, reachable cities, multi-leg trips, and route plans under a distance constraint. It counts route segments with successor numerals and adds the segment counts of a multi-leg trip with successor arithmetic.

**Library Management** records fifteen books, authors, genres, members, and loans. It checks availability, searches the catalogue, recommends available books from a borrower's genres, traverses a recursive genre graph, and solves a distinct-book allocation puzzle. It counts each member's loans with successor numerals and adds them into a library-wide total.

**Game World Adventure** models a connected fantasy map, player inventories, items, enemies, quests, and quest dependencies. It performs safe map search, evaluates whether a player can complete or access a quest, and produces item-puzzle solutions. It counts path steps with successor numerals and adds the steps of a journey through a checkpoint.

## Structure

Each domain has the same three files:

- `kb.pl` contains domain facts, rules, recursive reasoning, paths, and puzzles.
- `utils.pl` contains simple recursive list and successor-numeral predicates.
- `tests.pl` loads the other two files, contains plunit tests, and ends with commented interactive examples.

`COMP480-Mini-Project-2-Report.pdf` is the project report.

## Running a knowledge base

Open PowerShell in the project directory. The commands below use the installed SWI-Prolog path on this computer; change it if yours is different (on macOS or Linux, use `swipl`). Load one domain at a time because some predicate names are shared.

```powershell
& 'C:\Program Files\swipl\bin\swipl.exe' -s Transportation/kb.pl -s Transportation/utils.pl
& 'C:\Program Files\swipl\bin\swipl.exe' -s Library/kb.pl -s Library/utils.pl
& 'C:\Program Files\swipl\bin\swipl.exe' -s GameWorld/kb.pl -s GameWorld/utils.pl
```

You can also load a domain the way the handout shows: start SWI-Prolog inside the domain folder and enter `[kb].` then `[utils].`

Example queries (run in their corresponding domain):

```prolog
?- reachable(vancouver, kelowna).
true.
?- shortest_route(vancouver, kelowna, Path, Distance).
Path = [vancouver,surrey,abbotsford,chilliwack,hope,merritt,kelowna], Distance = 415.
?- multi_leg_route(vancouver, abbotsford, hope, Path, Segments).
Path = [vancouver,surrey,abbotsford,chilliwack,hope], Segments = s(s(s(s(0)))).
?- books_by_author(austen, Books).
Books = [b5,b6].
?- library_loan_total(Total).
Total = s(s(s(s(s(0))))).
?- path(village, dungeon, Path).
Path = [village,forest,castle,dungeon] ; ...
?- item_assignment(Ranger, Mage, Scout).
```

## Tests

The suites have 16 (Transportation), 16 (Library), and 18 (Game World) tests, 50 in total. They cover direct and failed relations, recursion, path safety, list processing, backtracking puzzles, and successor numerals.

```powershell
& 'C:\Program Files\swipl\bin\swipl.exe' -q -s Transportation/tests.pl -g run_tests -t halt
& 'C:\Program Files\swipl\bin\swipl.exe' -q -s Library/tests.pl -g run_tests -t halt
& 'C:\Program Files\swipl\bin\swipl.exe' -q -s GameWorld/tests.pl -g run_tests -t halt
```

To try the example queries at the end of a `tests.pl` file, load that file in SWI-Prolog and enter the queries at the prompt. Use `;` after an answer to ask for another solution.

## Prolog concepts demonstrated

Facts store the initial data; rules derive new information. Recursive predicates traverse road, genre, map, and dependency graphs. Unification binds query variables, while Prolog backtracking generates alternative routes, recommendations, and puzzle assignments. The project uses explicit visited lists for finite graph search, recursive list utilities for membership, joining lists and duplicate removal, and terms such as `0`, `s(0)`, and `s(s(0))` for successor-numeral counting and addition.

## Recursion and backtracking in plain language

Think of a recursive predicate as a rule that solves one small part now and asks the same rule to solve the rest.

- `reachable/2`, `route/3`, `can_reach/2`, `path/3`, and `genre_path/3` begin at one node, try a neighbouring node, and repeat until they reach the target. Their **base case** is "the current node already is the target." Their **recursive case** is "move to an unvisited neighbour and keep searching." The visited list is the memory of places already used, so a two-way connection cannot make the search loop forever.
- `route_distance/2` takes the first road distance, recursively finds the distance of the remaining route, and adds the two. `succ_length/2` similarly removes one list item at a time and wraps the answer in one more `s(...)`. `succ_add/3` moves one `s(...)` at a time from its first argument onto the result, so `succ_add(s(s(0)), s(0), R)` gives `R = s(s(s(0)))`.
- `dependencies_met/2` checks every prerequisite of a quest. For each one, the player must have completed it and the prerequisite's own requirements must also be met. Its visited list makes an accidental circular dependency fail safely rather than recurse forever.

Backtracking is Prolog's built-in "try the next option" behaviour. If a road, path branch, or puzzle choice later fails, Prolog returns to the most recent choice and tries another matching fact. For example, `route/3` can produce another simple route when you ask for `;`, and `allocation/3` or `item_assignment/3` tries different available, distinct choices until it finds each valid assignment. The `\+` and `\=` checks reject choices that would revisit a node or break a constraint.

## Team

Built by Pushpdeep Sandhu (team leader), Arundeep Singh, Juskaran Dhanjal and Inder Nijjar.
