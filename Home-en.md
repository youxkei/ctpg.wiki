# About ctpg
_**ctpg**_ is a library which can generate a parser at compile-time in D programming language.

# Features
* This library generates a parser from [DSL](http://en.wikipedia.org/wiki/Domain-specific_language) which is made from [PEG](http://en.wikipedia.org/wiki/Parsing_expression_grammar).
* A generated parser by ctpg works at both run-time and compile-time.
* It accepts string, wstring, dstring and ForwardRange whose element type is char, wchar or dchar as input.
* It is a [recursive descent parser](http://en.wikipedia.org/wiki/Recursive_descent_parser).
* Hence it does lexical analysis and parsing at a time. No need to do it separately.
* It can convert the result of parsing point by point.
* Since it works at compile-time, it helps you to create a new DSL.
* Meaningful error messages with correct line number by using #line.

# Comparison of ctpg with boost::spirit::qi and Parser Combinator
Like ctpg,

* [C++](http://en.wikipedia.org/wiki/C%2B%2B)'s boost::spirit::qi
* [Scala](http://en.wikipedia.org/wiki/Scala_%28programming_language%29)'s Parser Combinator

are generators of recursive descent parser.

### Difference between ctpg and boost::spirit::qi
Like ctpg, boost::spirit::qi doesn't generate parser at run-time and can convert the result of parsing.

But, a source code which is written by using boost::spirit::qi is, I think, so ugly and not intuitive.

The way of ctpg is different. Since ctpg generates a parser from DSL made from PEG, a source code using ctpg is intuitive and easy to read.

Certainly using ctpg makes compilation of dmd slow, but it is still fast.

Importantly, ctpg's parser can work at compile-time, but boost::spirit::qi's cannot.

### Difference between ctpg and Parser Combinator
The most important difference is the process in which a parser is generated.

Parser Combinator generates a parser at run-time whenever the parser is called.

But ctpg generates a parser once at compile-time and regenerate is not needed.

# How to use ctpg
* Appropriately prepare ctpg.
* Import ctpg.

```d
import ctpg;
```

* Write code as following.

```d
mixin(generateParsers(q{
    /* write DSL here */
    string hello = "hello" ss "world" >> (string s1, string s2){ return s1 ~ " " ~ s2 ~ "!!"; };
}));
```

* Notice: Don't insert a newline before the beginning of string literal, or a line in a error message passed by ctpg become wrong.

```d
mixin(generateParsers(
q{ // NG
}));
```

* Use the generated parser.

```d
void main(){
    assert(parse!hello("hello \t\t world") == "hello world!!");
    try{
        parse!hello("hello \t\t worrld");
    }catch(Exception ex){
        assert(ex.msg = `1: 10: error "world" is needed`);
    }
}
```

# Syntax of DSL
Please see [[Syntax]].