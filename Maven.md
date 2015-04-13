# MosaicAにMavenを入れるテスト
- Java 1.8 with Maven
- pbl.zip

## 既存プロジェクトにMavenを入れる
- 参考: http://did2memo.net/2012/12/03/how-to-convert-eclipse-project-with-ant-to-maven-project-procedure/
- 右クリック → 構成 → Mavenプロジェクトへ変換
  - groupIDとかはあんじょうする
- libを消す
- ビルドパスから.jarに通してたものを削除する
- pom.xmlを更新する

## Eclipseのm2eを1.5にアップデートする
- エラー: JREを1.8にしてもMavenを更新するとJ2SE1.4とかになる
- m2eの更新:  http://download.eclipse.org/technology/m2e/milestones/1.5

## プロジェクトファセットを1.8に設定できるようにする
- 参考: http://badbivouac.blog.fc2.com/blog-entry-4.html
- `Java コンパイラー・レベルが、インストールされている Java プロジェクト・ファセットのバージョンと一致しません。 ` というエラー
  - `右クリック → プロパティ → プロジェクトファセット` のJavaが1.8を選択できない
- マーケットプレイスから`Java 8 Facet for Web Tools for Eclipse Kepler SR2`をインストール
- とりあえずエラーは消えた