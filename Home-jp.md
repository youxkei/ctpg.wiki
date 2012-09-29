# 概要
ctpgとは、D言語によって書かれた、コンパイル時にパーサを生成する事ができるライブラリです。  
Compile Time Parser Generatorの頭文字を取って、ctpgという名前になっています。

# 特徴
ctpgの特徴は以下のとおりです。
* 比較的シンプルな構文

# 簡単な記法の紹介
## 一つのパーサの定義
一つのパーサは、以下のように書くことによって定義することができます。
```d
import ctpg;

mixin(generateParsers(q{
    string hoge = "hoge";
}));
```
このように、
```
型 名前 = パーサの定義 ;
```
という文法で定義し、この組み合わせでパーサを生成することができます。  
この例では、"hoge"にマッチするパーサを定義したことになります。  
これらのパーサはctpgに定義された、parse関数に渡すことによって、利用することができます。

# 
次に、簡単な電卓のパーサを生成してみましょう。
```d
import ctpg;
import std.array: join;
import std.conv: to;
import std.stdio;

mixin(generateParsers(q{
    @default_skip(defaultSkip)

    int root = addExp $;

    int addExp =
          mulExp !"+" addExp >> (lhs, rhs){ return lhs + rhs; }
        / mulExp !"-" addExp >> (lhs, rhs){ return lhs - rhs; }
        / mulExp;

    int mulExp =
          primary !"*" mulExp >> (lhs, rhs){ return lhs * rhs; }
        / primary !"/" mulExp >> (lhs, rhs){ return lhs / rhs; }
        / primary;

    int primary = !"(" addExp !")" / [0-9]+ >> join >> to!int;
}));

void main(){
    assert(parse!root("20 + 11 * ( 9 - 1 ) / 4").value == 42);
}
```
次の章では、この