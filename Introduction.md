## Introduction

These templates create program equates for the types of lists that are useful in creating logical IF/ELSE/END and CASE statements. But this also can be used for data lists that contain items that are going to be initialized with literals that might change over time.

This is a code generation technique that will remove the need to have to code equate code files by hand. You still have to code the template by hand to begin with, but maintenance of the template becomes easier over time and if you change or add a new entry, you recreate the equates file completely and accurately.

At the same time, you create a comma-delimited file (CSV), a data source that contains the entries that you can actually read and process to create more procedure or method code. This allows you an opportunity to automate more generic pattern code. As you get more practiced at generation, you will start seeing more patterns that can be automated.

These equate generators, have numerous techniques that allow code generations as #UTILITY or #EXTENSION templates. In most cases, you have both types for a specific subject of generation. These were created for some of the projects that have been worked on. Some of these are even used in production systems with some of the individuals that found them useful.

There are a few examples that use imported data downloaded from the internet. It reads a source file with the template language and creates the equates for program language source file you have made a choice to program. You need a source-of-truth document. I can be the template, an import file, a CSV, or an SQL file to begin with. You can read that file, process with a utility of some kind, and produce your source equates include file in your preferred computer language.

You have to deal with some delimited data source file, read it, output the specific computer source language of choice, create your CSV or other additional data source file, and you sh

The [BUSINESS](https://github.com/RobertArtigas/RYBEQUATES/wiki/The-BUSINESS-Equates) equates example produces equates in the computer languages for Clarion, CSharp, Python, TypeScript, and JavaScript. It produces Data Sources in CSV, XML, and JSON. 

##

[Code](https://github.com/RobertArtigas/RYBEQUATES) 
[Wiki](https://github.com/RobertArtigas/RYBEQUATES/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
###

Some say the world will end in fire, <br/>
Some say in ice. <br/>
From what I’ve tasted of desire <br/>
I hold with those who favor fire. <br/>
But if it had to perish twice, <br/>
I think I know enough of hate <br/>
To say that for destruction ice <br/>
Is also great <br/>
And would suffice. <br/>
_Fire and Ice - Robert Frost_ <br/>