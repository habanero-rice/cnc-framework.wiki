# Tuning CnC Applications

## Separation of concerns in CnC

CnC provides a superior separation of concerns between the high-level
application design and the platform-specific performance tuning details.
The application's CnC graph specification
(also called the <i>domain specification</i>)
contains only the constraints necessary for program correctness.
The programmer can provide separate <i>tuning specifications</i>,
which provide additional constraints to improve some aspect of performance.
A common example is adding constraints to computation steps to improve
temporal and/or spasial locality.

Separating the tuning constraints from the basic graph constraints
improves the maintainability of the source code,
since there is a clear distinction between
which constraints are necessary for correctness
and which are simply there for performance optimization.

## The tuning language

The Habanero CnC framework provides a domain-specific language (DSL)
for tuning application performance.
The DSL somewhat resembles the graph specification DSL.

### Structure

All CnC graph specifications should have the following structure:

* Zero or more _«item-collection-tuning»_ declarations
* Multiple _«step-function-tuning»_ declarations

### Syntax

#### Tuning declarations

Declaring an item collection tuning:

`[` _«collection-name»_ `]` `:` `{` _«property-name»_ `:` _«property-value»_ `,` _..._ `}` `;`

Declaring a step collection tuning:

`(` _«collection-name»_ `)` `:` `{` _«property-name»_ `:` _«property-value»_ `,` _..._ `}` `;`

#### Comments and Whitespace

The graph spec supports C-style block comments (`/* ... */`) and C++-style line comments (`// ...`). Whitespace is not significant since all declarations are terminated by a sentinel (e.g. `;` or `,`).

## Currently supported tunings

The following tunings are supported on both the OCR and iCnC runtime backends.

### Distribution functions

You can declare distribution functions using the `distfn` property.
You can use the special variable `$RANK` to get the number of ranks
(or policy domains in OCR).

### Step priorities

You can set a weight for step exectution order using the `priority` property.
A larger value means higher priority.
The value is assumed to be a signed integer value,
with a default priority of zero.

## Using a tuning specification

You can specify one or more tuning files, via the `-t` flag,
to use when generating the application/runtime scaffolding code.

    ucnc_t -t tuningA.cnct -t tuningB.cnct graph.cnc

Since the translator tool can accept multiple tuning files as input,
the programmer can keep orthogonal tuning specifications in separate files,
and then mix-and-match the tunings to find the ideal combination for a given
hardware platform or application input.

## Tuning examples

[Example tunings for Smith-Waterman](../tree/master/examples/SmithWaterman/tunings)
