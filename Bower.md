参考: http://qiita.com/oreo3@github/items/eb790fc091aa28af8d33 

# node.jsのインスコ
- Win: 公式から落としてインスコ https://nodejs.org/download/ 

# Bower
## インスコ
### Windows
- npm install bower -g
     - -g グローバルにインストール(なしだとローカル，その場にbowerにしか入らない)
- bower -v
     - 確認

### Mac
- node.jsのインストール
    - brew install node
    - node -v で確認
- bowerのインストール
    - npm install -g bower
    - bower -v で確認
- bower.jsonがあるディレクトリで bower install すると全部はいる



## 初期化
- bower init
     - 質問いっぱいされる
 ```
 name: MosaicA
 version: 0.0.0
 description:
 main file: index.js
 what types of modules does this package expose?
 keywords:
 authors: tktk <tktk.stereoman@gmail.com>
 license: MIT
 homepage: https://github.com/CloudSpiralC2/MosaicA
 set currently installed components as dependencies? Yes
 add commonly ignored files to ignore list? Yes
 would you like to mark this package as private which prevents it from  being accidentally published to the registry? Yes
 ```

## インストール先の変更
- bowerはルートに，componentsはjsファイルのところに置きたい
- .bowerrcをルートに作成する


## パッケージのインスコ
- bower install jQuery
 - 規定のフォルダにパッケージを置く
- bower install jQuery --save
 - インストール & bower.jsonに依存関係(dependencies)を記述

## polymer
- bower install --save Polymer/polymer#^1.0.0
> > > 