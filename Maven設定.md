# MavenToTomcatWithJersey
Mavenを使って既存のリモート(ローカルも化)のtomcatにJerseyで作成したWebサービスをデプロイする

## 環境 
- tomcat7
- Maven 3.3.1
- Java 1.8系

## tomcat側

### tomcat-users.xml

    <tomcat-users>
      <user username="user" password="pass" roles="manager-gui,manager-script" />
    </tomcat-users>

- Managerまわりが入っていなかった場合
    - yum install tomcat7-admin-webapps

## maven側
### setting.xml修正
mavenが参照する設定ファイル。Eclipseで確認する場合は設定>maven>ユーザー設定


      <settings>
        <servers>
          <server>
            <id>tomcat-test</id>
            <username>user</username>
            <password>pass</password>
          </server>
        </servers>
      </settings>

###  pom.xml
    <!-- Tomcat plugin -->  
    <plugin>  
        <groupId>org.apache.tomcat.maven</groupId>  
        <artifactId>tomcat7-maven-plugin</artifactId>  
        <version>2.2</version>  
        <configuration>  
            <server>tomcat-test</server>
            <path>/hogehoge</path>  
            <url>http://SERVER_ADDRESS:8080/manager/text</url>  
        </configuration>  
    </plugin>

### pom.xmlにまとめて書くやり方

    <!-- Tomcat plugin -->  
    <plugin>  
        <groupId>org.apache.tomcat.maven</groupId>  
        <artifactId>tomcat7-maven-plugin</artifactId>  
        <version>2.2</version>  
        <configuration>   
            <server>tomcat-test</server>
            <path>/hogehoge</path>  
            <update>true</update>  
            <url>http://SERVER_ADDRESS:8080/manager/text</url>  
            <username>user</username>  
            <password>pass</password>  
        </configuration>  
    </plugin>

## 実行
- goals
 `package tomcat7:deploy`
- deployではすでに存在している場合上書きしてくれない模様なので
 `tomcat7:redeploy`

### Eclipse上でのエラー
- Dmaven.multiModuleProjectDirectory system propery is not set
 - `-Dmaven.multiModuleProjectDirectory=$M2_HOME` を`Window-> Preference -> Java -> Installed JREs -> Edit`の`Default VM arguments `に入力
 - 参考: http://stackoverflow.com/questions/29330577/maven-3-3-1-eclipse-dmaven-multimoduleprojectdirectory-system-propery-is-not-s
- 他にもJavaがない，みたいなことを言われるときは，`JREシステムライブラリー右クリック → プロパティ → 環境 → 互換性のあるJREにチェック`