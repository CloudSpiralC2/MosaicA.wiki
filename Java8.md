# MosaicAでJava8が必要かもしれないのでメモ
- 並列処理したい
- Java8なら簡単にかけるらしい
- tomcat7 java8 → 動かない
- tomcat8 java8 → 動かない
- jerseyが原因っぽい 
- 敵はJerseyにあり
- tomcat7 java8も動作確認
 - jersey2.7以降だといけるっぽい
- ラムダ式は動いたけどモザイク処理が動かない 
- org.glassfish.jersey.internal.util.Base64.encode()に問題ありか？ ← いまここ
 - https://java.net/jira/browse/GLASSFISH-20822

## eclipse設定 
- http://javatechnology.net/tool/eclipse-kepler-java8/
 - デフォルトではラムダ式など認識してくれないのでここの通りに

## Linux設定(サーバ)
- 問題
 - AWSで使ってるjdkは1.7
 - AWSで使ってるtomcatは7
      - どちらもJava8に対応してない？

### Java8
- `$ sudo yum -y install java-1.8.0-openjdk-devel`
- `$ sudo alternatives --config java`   // 1.8を選択

### Jersey
- https://jersey.java.net/download.html から Jersey JAX-RS 2.0 RI bundle をダウンロード
- 解凍したlib, ext, api直下にあるjarをアプリのlibにいれる
 - ただしjavax.servlet-api-3.0.1.jarは入れない
- もともとあるjerseyのjarは jersey-*, jsr311-api-1.1.1.jarを削除する
- web.xmlの書き換え

```
	<servlet>
		<servlet-name>MosaicA</servlet-name>
		<servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>

		<init-param>
			<param-name>com.sun.jersey.config.property.packages</param-name>
			<param-value>jp.cspiral.mosaica</param-value>
		</init-param>
	</servlet>
```

を

```
	<servlet>
		<servlet-name>MosaicA</servlet-name>
		<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>

		<init-param>
			<param-name>jersey.config.server.provider.packages</param-name>
			<param-value>jp.cspiral.mosaica</param-value>
		</init-param>
	</servlet>
```


### tomcat8 (たぶんいらない)
- install
 - `$ sudo yum install tomcat8 tomcat8-webapps`

- Tomcatの細かい設定
 - CORSフィルタを入れる 

     - `sudo wget -O /usr/share/tomcat8/lib/cors-filter-2.1.2.jar http://search.maven.org/remotecontent?filepath=com/thetransactioncompany/cors-filter/2.1.2/cors-filter-2.1.2.jar`
  
     - `sudo wget -O /usr/share/tomcat8/lib/java-property-utils-1.9.1.jar http://search.maven.org/remotecontent?filepath=com/thetransactioncompany/java-property-utils/1.9.1/java-property-utils-1.9.1.jar`


 - web.xmlの編集 (http://software.dzhuvinov.com/cors-filter-installation.html)
     - 必要ならば
```
 	<filter>
		<!-- The CORS filter with parameters -->
		<filter-name>CORS</filter-name>
		<filter-class>com.thetransactioncompany.cors.CORSFilter</filter-class>
		
		<!-- Note: All parameters are options, if omitted the CORS 
		     Filter will fall back to the respective default values.
		  -->
		<init-param>
			<param-name>cors.allowGenericHttpRequests</param-name>
			<param-value>true</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.allowOrigin</param-name>
			<param-value>*</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.allowSubdomains</param-name>
			<param-value>false</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.supportedMethods</param-name>
			<param-value>GET, HEAD, POST, OPTIONS</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.supportedHeaders</param-name>
			<param-value>*</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.exposedHeaders</param-name>
			<param-value>X-Test-1, X-Test-2</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.supportsCredentials</param-name>
			<param-value>true</param-value>
		</init-param>
		
		<init-param>
			<param-name>cors.maxAge</param-name>
			<param-value>3600</param-value>
		</init-param>
	</filter>
	<filter-mapping>
		<!-- CORS Filter mapping -->
		<filter-name>CORS</filter-name>
		<url-pattern>*</url-pattern>
	</filter-mapping>
```
- tomcatのJavaの設定
     - conf/tomcat8.conf 
     - JAVA_HOME = "java8の位置" (/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.31-2.b13.5.amzn1.x86_64/jre)
     ="/usr/lib/jvm/jre"



