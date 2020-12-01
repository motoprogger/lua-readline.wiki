Lua-readline is a Lua library aiming at providing the most complete set of [libreadline](https://tiswww.case.edu/php/chet/readline/rltop.html) features to Lua programs.

Currently supported features are:
1. General invocation of `readline()` to request a line of user input
2. Word completion based on a pre-created table of possible words (filtered by the prefix the user has already typed in) or a custom Lua iterator
3. History support
