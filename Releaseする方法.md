## ルール
1. 直したいところが見つかったら、Issueを書く。
2. できそうな人が、やります～ってコメントする
3. ブランチを切って修正する
4. プルリク出す
5. 一人以上からapproveもらう
6. もらったら、releaseコマンド(下記の補足参照)打って、pushする
7. プルリクをマージする

Releaseコマンド打ち忘れても別に大丈夫です
ぼくが適当に打っときます

## Releaseの仕方

タグの意味は、こちらを参考にしてください。これ、めっちゃわかりやすい
https://www.lyzon.co.jp/blog/2019/20191017_how_to_attach_version_name/  

## 補足

v1.0.0の
一番右を1増やしたいとき
`yarn release:patch`
真ん中を1増やしたいとき
`yarn release:minor`
一番左を1増やしたいとき
`yarn release:major`  

とターミナルに入力してください。  
そうすると、  
package.jsonに書かれているversionが対応する分だけ上がり、CHENGELOGが更新され、Gitのtagがつけられ、リリースコミットがされます。    

それらの変更を最後にpushしてください。(タグはpushされないので、別でpushコマンドを打つ必要がある。)  
`git push origin HEAD`  
`git push origin --tags`  

プルリクをマージして終了です

## もし間違ったリリースコマンドを打ったら
CHANGELOGの更新と、package.jsonの更新を含むリリースコミットを消す  
`git reset --hard "HEAD^"`  
tagを消す  
`git tag -d タグの名前`  
  
これでリリースコマンドを打つ前に戻ります。（たぶん）

これらは、standard-versionっていうやつを使ってるので、詳しいところはそちらを参考にしてください！  
https://github.com/conventional-changelog/standard-version