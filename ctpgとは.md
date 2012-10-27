# 概要
ctpgとは、D言語によって書かれた、コンパイル時にパーサを生成する事ができるライブラリです。  
Compile Time Parser Generatorの頭文字を取って、ctpgという名前になっています。  
ANTLRやYaccのようには動作せず、  
Scalaの標準ライブラリのモジュールの一つである、パーサコンビネータと同じように動作します。

# 特徴
ctpgの特徴は以下のとおりです。
* 比較的シンプルな構文
* 比較的わかりやすいエラーメッセージ
* コンパイル時にパーサが生成される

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
定義されたパーサは、ctpg内で定義されたparse関数にテンプレート引数として渡すことによって、利用することができます。
```d
import ctpg, std.algorithm, std.conv;

mixin(generateParsers(q{
    string hoge = "hoge";
}));

void main(){
    auto result = parse!hoge("hoge");
    // result.match には、hogeがマッチしたかどうかが代入される。
    assert(result.match);
    // result.value には、パーサが返した値が代入される。
    assert(result.value == "hoge");
    // 入力として、string以外にも文字型を要素型とするRangeを渡すことも出来る。
    auto result2 = parse!hoge("hoge".map!(to!dchar)());
    assert(result2.match);
    assert(result2.value == "hoge");
}
```
## 複数のパーサの定義
以下のように、複数のパーサを定義することができます。
```d
import ctpg;

mixin(generateParsers(q{
    string hoge = "hoge";
    string piyo = "piyo";
}));

void main(){
    assert(parse!hoge("hoge") == "hoge");
    assert(parse!piyo("piyo") == "piyo");
}
```
## パーサの組み合わせ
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