ctpgは、D言語用の静的型付けパーサジェネレータライブラリです。再起下降構文解析を行うパーサを生成します。実行時では解析結果がメモ化されるので、パックラットパーサとなります。

## 目次
* [特徴](#feature)
* hoge

## 特徴 
ctpgの特徴は以下のとおりです。
* コンパイル時にパーサが生成される
* 生成されたパーサはコンパイル時に動作する

# 導入方法

== 簡単な記法の紹介 =
=== 一つのパーサの定義 ===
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
という文法で定義し、この組み合わせでパーサを生成することができます。<br />
この例では、"hoge"にマッチするパーサを定義したことになります。<br />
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
}
```
入力として、stringだけでなく、wstringやdstring、文字型を要素とするForwardRangeを渡すこともできます。
```d
import ctpg, std.algorithm, std.conv;

mixin(generateParsers(q{
    string hoge = "hoge";
}));

void main(){
    // wstring
    auto result1 = parse!hoge("hoge"w);
    assert(result1.match);
    // 入力の型が何であっても、hogeはstringの結果を返す。
    assert(result1.value == "hoge");

    // dstring
    auto result2 = parse!hoge("hoge"d);
    assert(result2.match);
    assert(result2.value == "hoge");

    // ForwardRange!char
    auto result3 = parse!hoge("hoge".map!(to!char));
    assert(result3.match);
    assert(result3.value == "hoge");
}
```
=== 複数のパーサの定義 ===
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
=== パーサを組み合わせる：連結 ===
以下のように、パーサを並べて書くと、それらを連結させることができます。<br />
連結したパーサの型は、それぞれのパーサの型のタプルとなります。
```d
import ctpg;

mixin(generateParsers(q{
    Tuple!(string, string) hogepiyo = hoge piyo;
    string hoge = "hoge";
    string piyo = "piyo";
}));

void main(){
    assert(parse!hogepiyo("hogepiyo") == tuple("hoge", "piyo"));
}
```
=== パーサを組み合わせる：変換 ===
=== その他 ===
== チュートリアル ==
== リファレンス ==
== 既知のバグ ==