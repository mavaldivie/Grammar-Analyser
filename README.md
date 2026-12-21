# Grammar Analyser

A Python toolkit for analysing context-free grammars, written for the Compilers course at the Universidad de La Habana (2020).

## Features

- Parses a grammar from plain text (`Grammar_Formatter.py`).
- Computes FIRST and FOLLOW sets.
- Detects and removes left recursion and common prefixes.
- Builds LL(1) parsing tables and checks whether a grammar is LL(1).
- Builds SLR(1), LR(1) and LALR(1) parsers and their automata.
- Produces derivation trees for input strings.

The entry point is the `GAC` class in `cmp/Grammar_Analyzer_Controller.py`. Parsers live in `cmp/Parser_*.py`, and lexer, regex and automata utilities in `cmp/tools/`.
