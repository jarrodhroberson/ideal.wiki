# Why IDEAL?

This is an experiment in creating an idealized syntax and grammar for a general purpose programming language.

<dl>
<dt>Immutable:</dt><dd>data is immutable, just like the real world.</dd>
<dt>Declarative:</dt><dd>you declare how things should be not how they should be done</dd>
<dt>Explicit:</dt><dd>explicit is better than implicit</dd>
<dt>Abstract:</dt><dd>the result is an abstract syntax and grammar, it is not domain specific</dd>
<dt>Language</dt>
</dl>
IDEAL is basically an metadata language for programming.

## Motivation

There has been many attempts at creating languages, both textual and graphical that are "design languages".
Things that should be extremely simple and clear end up being extremely complex and obfuscated. See Also: UML

My motivation is to create a textual representation of a metadata language for programming languages.
IDEAL is language that is about programming languages.

IDEAL should allow you to represent any other language. That is you should be able to describe any other programming language in IDEAL and thus generate that other language's source code from IDEAL source code.

In programming languages there are generally two main things that need to be represented.

1. Data
1. Logic that is applied to that Data

In most languages either the syntax and definition of the data or the logic suffers for the other. In some cases both the data and the logic syntax suffers.

IDEAL will try and address this with specializations for expression of the data definition and the logic that works on that data with little to no compromise in either for the other.

## Principles

1. Data is immutable.
1. Data is strongly explicitly typed.
1. State is a temporal representation of Data.
1. Logic is what creates new State.
1. Logic is declarative.