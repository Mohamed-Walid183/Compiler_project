
# Compiler Design – Lexer & Parser

A Compiler Design project developed using **Java and JavaCC** as part of the Compiler Design course at the Faculty of Computers and Information, Menoufia University.

## Project Overview

The project implements the first two stages of a compiler, transforming source code into tokens and validating its structure against a simplified Java-like grammar.

## Project Goal

To gain practical experience in compiler construction and understand how programming language source code is analyzed, tokenized, and validated before reaching later compiler stages.

## What We Built

**1. Lexical Analyzer (Lexer)**
- Built a Lexer to recognize and classify source code into tokens.
- Handled keywords, identifiers, numbers, strings, operators, and punctuation.
- Added support for whitespace handling and single-line and multi-line comments.
- Implemented token output and counting.

**2. Syntax Analyzer (Parser)**
- Designed grammar rules to validate program structure.
- Implemented parsing for variable declarations, statements, and expressions.
- Supported operator precedence and control-flow statements (`if`, `while`, `for`, etc.).
- Added support for classes, methods, constructors, packages, and imports.
- Implemented a Symbol Table to collect and organize token information.
- Added syntax error handling and test cases.

## Technologies

- Java
- JavaCC
- Compiler Design
- Context-Free Grammars (CFG)
- Lexical and Syntax Analysis

