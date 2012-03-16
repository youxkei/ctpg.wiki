# ctpgについて
ctpgは、D言語でコンパイル時にパーサを生成する事ができるライブラリです。

# ctpgの特徴
* [PEG](http://ja.wikipedia.org/wiki/解析表現文法)をすこし改良・変更した[DSL](http://ja.wikipedia.org/wiki/ドメイン固有言語)からパーサを生成します。（DSLの名前はまだ決まってないので、単にDSLと呼びます。）
* 生成されたパーサは、コンパイル時、実行時どちらでも動作します。
* 生成されたパーサはstring, wstring, dstringと要素の型がchar, wchar, dcharのForwardRangeを入力として受け付けます。
* ctpgは[再帰下降パーサ](http://ja.wikipedia.org/wiki/再帰下降構文解析)を生成します。
* そのため、字句解析と構文解析が同時に行われます。別々に実行する必要がありません。
* パースした結果を逐一変換することができます。
* コンパイル時に動作するので、新たなDSLを作る際に役立ちます。
* #lineを使ってエラーメッセージの行数と実際の行数を合わせているため、エラーが出た場所が分かりやすいです。

# Parser Combinatorやboost::spirit::qiとの比較
ctpgと同様に、

* [C++](http://ja.wikipedia.org/wiki/C%2B%2B)のboost::spirit::qi
* [Scala](http://ja.wikipedia.org/wiki/Scala)のParser Combinator

は再帰下降パーサを生成するパーサジェネレータです。

### ctpgとboost::spirit::qiの違い
boost::spirit::qiはctpgと同様に、実行時にパーサを生成する必要がありませし、パース結果を変換することもできます。

しかし、boost::spirit::qiで書かれたパーサはとても汚く、お世辞にも直感的とは言いづらいと思われます。

ctpgは、PEGに似たDSLを用意し、それを通してコンパイル時にパーサを生成するため、とても直感的です。

ctpgを使うとコンパイル時間は通常より遅くなりますが、それでもdmdのコンパイルは十分高速です。

更に重要なことに、ctpgに生成されたパーサはコンパイル時に実行可能ですが、boost::spirit::qiはそうではありません。

### ctpgとParser Combinatorの違い
ctpgとParser Combinatorの最大の違いは、生成される段階だと思われます。

Parser Combinatorは実行時に、関数が呼び出されるたびごとに生成されます。

ctpgではコンパイル時に一度生成するだけ良く、コンパイル時にも実行時にも最生成する必要がありません。

# 使い方
* 適当にctpgを準備します。
* ctpgをインポートします。

```d
import ctpg;
```

* 以下のようにコードを書きます。

```d
mixin(generateParsers(q{
    /* write DSL here */
    string hello = "hello" ss "world" >> (string s1, string s2){ return s1 ~ " " ~ s2 ~ "!!"; };
}));
```

* 注意：文字列リテラルの前に改行を入れないでください。ctpgが吐くエラーの行数が乱れます。

```d
mixin(generateParsers(
q{ // NG
}));
```

* 生成したパーサを使います。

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

# DSLの文法
[[文法]]を参照してください。