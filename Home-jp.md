# ctpgについて
ctpgは、D言語でコンパイル時にパーサを生成する事ができるライブラリです。

# ctpgの特徴
* [PEG](http://ja.wikipedia.org/wiki/解析表現文法)をすこし改良・変更した[DSL](http://ja.wikipedia.org/wiki/ドメイン固有言語)からパーサを生成します。（DSLの名前はまだ決まってないので、単にDSLと呼びます。）
* 生成されたパーサは、コンパイル時、実行時どちらでも動作します。
* 生成されたパーサは任意の要素型を持つForwardRangeを入力として受け付けます。そのため、文字列やトークンの配列を生成されたパーサに渡すことができます。
* ctpgは[再帰下降パーサ](http://ja.wikipedia.org/wiki/再帰下降構文解析)を生成します。
* パースした結果を逐一変換することができます。
* コンパイル時に動作するので、新たなDSLを作る際に役立ちます。
* #lineを使ってエラーメッセージの行数と実際の行数を合わせているため、エラーが出た場所が分かりやすいです。

# boost::spirit::qiとの比較
ctpgと同様に、[C++](http://ja.wikipedia.org/wiki/C%2B%2B)のboost::spirit::qiは再帰下降パーサを生成するパーサジェネレータです。

boost::spirit::qiはctpgと同様に、実行時にパーサを生成する必要がありませし、パース結果を変換することもできます。

しかし、boost::spirit::qiで書かれたパーサは、C++の文法の範囲内で書かれているので、それっぽく見えません。

ctpgは、PEGに似たDSLを用意し、それを通してコンパイル時にパーサを生成するため、とてもそれっぽいです。

ctpgを使うとコンパイル時間は通常より遅くなりますが、それでもdmdのコンパイルは十分高速です。

重要なことに、ctpgに生成されたパーサはコンパイル時に実行可能ですが、boost::spirit::qiはそうではありません。

更に、boost::spirit::qiを使うことで出るエラーメッセージは分かりにくいことで有名ですが、ctpgは分かりやすいエラーメッセージを出してくれます。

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