## ルール
1. 直したいところが見つかったら、Issueを書く。
2. できそうな人が、やります～ってコメントする
3. ブランチを切って修正する
4. プルリク出す
5. 一人以上からapproveもらう
6. もらったら、releaseコマンド打って、pushする
7. プルリクをマージする

Releaseコマンド打ち忘れても別に大丈夫です
ぼくが適当に打っときます

## Releaseの仕方

1. ファイルを変更して git add する
2. git cz をしてコミット
3. CHANGELOG.md を生成したくなったらリリースコマンド(下記参照)を実行する
4. 変更とタグをリモートにプッシュする

タグの意味は、こちらを参考にしてください。これ、めっちゃわかりやすい
https://www.lyzon.co.jp/blog/2019/20191017_how_to_attach_version_name/  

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
