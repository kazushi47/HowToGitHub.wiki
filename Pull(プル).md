# Pull(プル)とは
簡単に言うと、リモートリポジトリの内容をローカルリポジトリに適用(コピー)することです。  
最初に行った動作がクローンで、それ以降はプルによってリモート・ローカル間の同期をはかります。  
  
また、フェッチという動作も同期をはかることができます。  
プルとフェッチの違いは調べていただければわかると思います。難しい話ではないと思います。  
今回使用するGitHub Desktopはプルとフェッチはセット操作のようになるので、厳密に考える必要はとりあえずありません。  
  
# プルの方法
## プル対象のファイルを作成しておく
まず、プルする理由作りのためにGitHub上で新規ファイルを作成してみましょう。  
![pull_addfile](https://user-images.githubusercontent.com/61966044/91712725-4c54d700-ebc3-11ea-8e24-c080de326117.png)  
上のように、Add file -> Create new file で作成できます。  
  
![pull_editfile](https://user-images.githubusercontent.com/61966044/91713183-3b589580-ebc4-11ea-8932-4416f981ba1e.png)  
上のように、ファイル名と内容を記述します。  
  
![pull_editfile2](https://user-images.githubusercontent.com/61966044/91713307-7b1f7d00-ebc4-11ea-8a9c-121a17c156a8.png)  
コミットメッセージはデフォルトのまま、必要な説明を加えてから「Commit new file」をクリックすると新規ファイルが作成できます。  
  
![pull_addfile2](https://user-images.githubusercontent.com/61966044/91713529-ebc69980-ebc4-11ea-9f04-bc1cbbf4d4eb.png)  
リポジトリトップに戻ると、ファイルが追加されていることが分かります。  
では、ローカルへ移動してみましょう。  
  
## GitHub Desktopでプル(&フェッチ)する
![pull_fetch](https://user-images.githubusercontent.com/61966044/91713912-92ab3580-ebc5-11ea-8270-37258c9ffb17.png)  
上のボタンが「fetch origin」となっておりますので、押してみましょう。  
これでフェッチが行われます。  
  
![pull_pull](https://user-images.githubusercontent.com/61966044/91714048-e4ec5680-ebc5-11ea-8fea-06db0f87e6e4.png)  
なんと！ボタンが「pull origin」に変わりました！下にも同じ意味のボタンが現れています。  
どちらでもよいので押すとプルすることができます。  
  
![pull_localfile](https://user-images.githubusercontent.com/61966044/91714287-5a582700-ebc6-11ea-9186-3e4cb761525e.png)  
無事プルすることができましたので、エクスプローラで確認してみると確かに作ったファイルがコピーされています。  
  
いかがでしたか？  
通常この操作を定期的に行いリモートの変更に対応することで、快適なローカル環境での開発に集中することができます。  
ローカル環境でありながら、チームでの開発が捗るということです。  
常に同期がなされるではなく、この操作を行うことでその時点の同期がなされるということを念頭に置いてください。