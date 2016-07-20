## geeksdk 提交jcent详细步骤

***

1.在某个模块中的`build.gralde` 中打开 `apply from: "bintrayUpload.gradle" ` 这句代码  
2.在某个模块中的`build.gralde` 中 修改当前包的版本号  `versionName "1.0.x"`   
3.在某个模块中的`local.properties` 填写相关开发者信息  
``` java
#bintray
bintray.user=xxx
bintray.apikey=xxx

#developer
developer.id=xxx
developer.name=xxx
developer.email=xxx
```
4.在某个模块中的`project.properties` 填写相关工程信息
其中，`project.name`   `project.artifactId`   `javadoc.name` 最好都统一一致为 `lib` 工程名称
``` java 
#project
project.name=XXlibrary
project.groupId=属于自己的组织名 例如：com.zgeekandroid.sdk
project.artifactId=XXlibrary
project.packaging=aar
project.siteUrl=github 网站的路径  如：https://github.com/zgeekandroid/geeksdk
project.gitUrl= git版本库的路径  如：https://github.com/zgeekandroid/geeksdk.git

#javadoc
javadoc.name=XXlibrary
```
5.然后在Android studio 右侧的`gradle`中 找到`XXlibrary  -> Tasks -> other` ,执行`sourceJar`
6.然后在Android studio 右侧的`gradle`中 找到`XXlibrary  -> Tasks -> other` ,执行`javadoc`

如果此时失败：   
              1.将工程中META-INF 拷贝到 `XXlibrary/build/docs/javadoc` 中，并且添加 压缩包 `javadoc.zip`  
              2.将`javadoc.zip` 拷贝到 ` XXlibrary/build/libs `下，并重命名为 `xxlibrary-1.0.x-javadoc.jar`  
              3.将工程中`pom`包 拷贝到 `XXlibrary/build/ `下，并将`pom-default.xml`中的文件进行修改.      
**注意这里里面的东西跟之前 `project.properties`  和  `local.properties` 是一致的**
``` xml
  <groupId>xxx</groupId>
  <artifactId>xxxlibrary</artifactId>
  <version>1.0.x</version>
  <packaging>aar</packaging>
  <name>xxxlibrary</name>
  <description>xxxlibrary</description>
  <url>xxx</url>
 <developers>
    <developer>
      <id>xxx</id>
      <name>xxx</name>
      <email>xxx</email>
    </developer>
  </developers>
```
4.然后在`Android studio` 右侧的`gradle`中 找到`XXlibrary  -> Tasks -> publishing `，执行`bintrayUpload`

  
如果成功：   
         1 .然后在`Android studio` 右侧的`gradle`中 找到`XXlibrary  -> Tasks -> other `,执行`javadocJar`   
         2 .然后在`Android studio` 右侧的`gradle`中 找到`XXlibrary  -> Tasks -> other `,执行`install`   
         3 .然后在`Android studio` 右侧的`gradle`中 找到`XXlibrary  -> Tasks -> publishing `，执行`bintrayUpload`   
