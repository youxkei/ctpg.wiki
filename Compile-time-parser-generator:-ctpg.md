ctpg is a typed parser generator library for D. Generated parser do Recursive Descent Parsing.

##<a name="wiki-index"/>Table of Contents
* [Table of Contents](#index)
* [Feature](#feature)
* [Installation](#installation)
* [Documentation](#documentation)

##<a name="wiki-feature"/>Feature
* You have to use PEG-like DSL to define a parser in ctpg.
* You can generate a parser at compile time and cannot at runtime.
* At runtime, A generated parser can memoize parsed result.
* A generated parser can accept not only string, but also ForwardRange whose element type is character.
* ctpg checks type of parsed result.

##<a name="wiki-installation"/>Installation
You can easily install ctpg using [DUB](https://github.com/rejectedsoftware/dub). Add the following `dependencies` into your `package.json`.

```json
{
    "name": "your_project",
    "dependencies": {
        "ctpg": "~master"
    }
}
```

##<a name="wiki-documentation"/>Documentation
[[Tutorial: Basics]]

[[Tutorial: Simple Arithmetic Expression]]

[[Tutorial: JSON]]

[[DSL Reference]]