# GitHubとは

まず、このWikiが載っているGitHubとは何だ？と言うところから説明します。  

GitHubとは2025年現在、チーム開発ツールとして最も広く利用されている開発プラットフォームです。  
Git（後述）をベースにしたサービスで、ソースコードの管理や共有、チーム開発の効率化を目的としています。  

噛み砕いて言うと、自分の作ったソースコードをインターネットに公開したり、他の人と協力して開発することが簡単になります。  

## Gitとは

先ほど`GitHubはGitをベースにしたサービス`と書きました。  
ではGitとは何か？について説明します。  
（念のためですが __GitHubの略称ではない__ です。）  
　  
Gitはソースコードを始めとした、ソフトウェアのバージョン管理ツールです。

## バージョン管理とは

誰かがこんなアプリを作りました。  
受け取った引数を掛け算して返す単純な機能です。

```python
import math

class Main:
  @staticmethod
  def main():
    calc = Main()
    nums = [2, 3, 4]
    print(calc.multiply(*nums))  # 2 * 3 * 4 = 24が表示される

  def multiply(self, *args: int) -> int:
    return math.prod(args)

Main.main()
```

ちゃんと動くことは確認できていますが、  
受け取ったあなたはよく使い方が分からないまま書き換えてみました。  

```diff
- import math
-
class Main:
  @staticmethod
  def main():
    calc = Main()
    nums = [2, 3, 4]
    print(calc.multiply(*nums))  # 1が表示された！バグだ！

  def multiply(self, *args: int) -> int:
-   return math.prod(args)
+   result = 1
+   for num in args:
+     result **= num
+   return result  

Main.main()
```

おっと、余計なことをしたのでバグが出てしまいました！（正しくは `result *= num` ですね）  
急いで元に戻す必要がありますが、修正前に何と書かれていたか覚えていません。  

ですがソースをGitで管理していた場合は __変更履歴が残っている__ ため、過去のソースに戻ることもできます。  
このように、いつ誰がどのようにソースコードを変更したか？を残すためのツールです。  

[次のページ](3_InstallGit.md)ではGitをインストールします。
