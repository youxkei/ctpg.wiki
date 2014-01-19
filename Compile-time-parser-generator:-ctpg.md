ctpg is a typed parser generator library for D. Generated parser uses Recursive Descent Parsing.

##<a name="wiki-index"/>Table of Contents
* [Table of Contents](#index)
* [Feature](#feature)
* [Installation](#installation)
* [Documentation](#documentation)

##<a name="wiki-feature"/>Feature
* You have to use PEG-like DSL to define parser
* You can generate parser at comple time and cannot at runtime
* At runtime, Generated parser can memoize result of parsing
* Generated parser can accept not only string, but also ForwardRange whose element type is character as input
* ctpg will check the type of parsing result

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