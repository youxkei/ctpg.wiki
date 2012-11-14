ctpgとは、D言語によって書かれた、コンパイル時にパーサを生成する事ができるライブラリです。  
Compile Time Parser Generatorの頭文字を取って、ctpgという名前になっています。  
ANTLRやYaccのようには動作せず、  
Scalaの標準ライブラリのモジュールの一つである、パーサコンビネータと同じように動作します。  
生成されるパーサは、[パックラットパーサ](http://ja.wikipedia.org/wiki/%E3%83%91%E3%83%83%E3%82%AF%E3%83%A9%E3%83%83%E3%83%88%E6%A7%8B%E6%96%87%E8%A7%A3%E6%9E%90)です。

# 特徴
ctpgの特徴は以下のとおりです。
* 比較的シンプルな構文
* 比較的わかりやすいエラーメッセージ
* コンパイル時にパーサが生成される

# 導入方法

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
    // 入力として、string以外にも、wstringやdstring、文字型を要素型とするRangeも渡すことも出来る。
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
## パーサを組み合わせる：連結
## パーサを組み合わせる：変換
## その他
# チュートリアル
# リファレンス
# 既知のバグ