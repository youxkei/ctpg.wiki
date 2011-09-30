# ctpg
ctpgは、D言語でコンパイル時にパーサを生成する事ができるライブラリです。

メモ化された再帰下降パーサ（＝Packratパーサ）を生成することができます。

BNFやPEGに似た構文定義文字列からパーサを生成します。

# 
PEGリテラルは、

    mixin dpeg!q{
        /* ここにPEGを書く */
    };

となります。

詳しくは、[[dpegの構文|syntax-j]]を見てください。

# 使い方
基本的に、

    import youkei.dpeg;
    mixin dpeg!q{
        /* ここにdpegを書く */
    };

のように記述します。

記述した場所に生成された関数がmixinされます。

# 簡単な例
いくつか簡単なdpegの例を紹介します。
## 自然数の四則演算式を計算する。
    import std.typecons;
    import youkei.dpeg;

    mixin dpeg!q{
        int addExp = mulExp (("+" / "-")  addExp)? >> (int lhs, Option!(Tuple!(string, int)) rhs){
            if(rhs.some){
                final switch(rhs.value[0]){
                    case "+":
                        return lhs + rhs.value[1];
                    case "-":
                        return lhs - rhs.value[1];
                }
            }else{
                return lhs;
            }
        };
    
        int mulExp = primary (("*" / "/")  mulExp)? >> (int lhs, Option!(Tuple!(string, int)) rhs){
            if(rhs.some){
                final switch(rhs.value[0]){
                    case "*":
                        return lhs * rhs.value[1];
                    case "/":
                        return lhs / rhs.value[1];
                }
            }else{
                return lhs;
            }
        };
    
        int primary = ^"(" addExp ^")" / num;
    
        int num = [0-9]+ >> (string[] nums){
            int result;
            foreach(i, num;nums){
                result = result * 10 + (num[0] - '0');
            }
            return result;
        };
    };
    
    unittest{
        assert(addExp("5*8+3*20").value == 100);
        assert(addExp("5*(8+3)*20").value == 1100);
    }

# 既知のバグ
## 閉じられていない括弧やとげ括弧や角形括弧があると生成に失敗する。
下のようなコードは、生成に失敗します。

    mixin dpeg!q{
        int foo = ^@a >> {
            string str = "(";
            return 0;
        };
    };

## dmd v2.054でコンパイルできない。
[Issue 6306](http://d.puremagic.com/issues/show_bug.cgi?id=6306)が原因です。

そのため、dmd v5.052でコンパイルしています。