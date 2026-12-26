# ibmi-cobol-examples

Examples of programming COBOL on the [IBM i](https://www.ibm.com/products/ibm-i)
platform using [IBM Bob](https://bob.ibm.com/) agentic code assist - **These are
examples, and are not production code**. See the [LICENSE](LICENSE) file for
limit of liability.

## Purpose of the project

This project demonstrates usage of agentic code assist to code modern COBOL
projects on IBM i. You will find new examples added over time.

The project is focused on the mechanics of writing modern ILE COBOL rather than
providing tools. These are examples of technique rather than of content.

## Contents of the project

### [picclaus](picclaus)

This ILE COBOL program + display file project provides a TN5250 "green screen"
application which allows you to scroll through a list of allowable COBOL
[PICTURE](https://www.ibm.com/docs/en/i/7.5?topic=clauses-picture-clause)
clauses.

### [cobolinfo](cobolinfo)

This ILE COBOL program + service program + display file project extends the
[picclaus](picclaus) application a TN5250 "green screen" application in 2 ways:

1. It extracts the content displayed by the program into a service program
   called by the main application program.
2. It adds a second mode which allows you to scroll through a list of allowable
   COBOL verbs.

### [jparse](jparse)

These are two COBOL examples which parse JSON, starting with using
[JSON PARSE](https://www.ibm.com/docs/en/cobol-zos/6.4?topic=statements-json-parse-statement)
on z/OS COBOL followed by IBM i COBOL using IBM i Db2 SQL's
[JSON_TABLE](https://www.ibm.com/docs/en/i/7.5?topic=functions-json-table).

### [syntax_examples](syntax_examples)

This directory contains simple, standalone ILE COBOL syntax examples
demonstrating various techniques such as table searching and comparisons (using
`SEARCH`, `SEARCH ALL`, etc.).

## Usage

- Deploy this project as a workspace to the IFS of your IBM i.
  - "IBM i: Deploy workspace" in IBM Bob.
- Execute the desired Makefile to build and install the application in the
  library of your choice.

See the individual Makefiles for more information on the particular programs.

## Future direction

Future updates will wrap the service program entries as web APIs.

- _Jack Woehr, Beulah, Colorado, 2026-11-05_
