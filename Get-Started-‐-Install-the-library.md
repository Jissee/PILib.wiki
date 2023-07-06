1. 在你的项目中的build.gradle文件的对应块中添加下面的依赖信息。   
Add the following gradle repository and dependency information to corresponding blocks of file build.gradle in your project.
```
repositories {      
    maven { url 'https://dl.cloudsmith.io/public/jissee/pilib/maven/' }
}    

dependencies {
    implementation fg.deobf('me.jissee.pilib:pilib-<MC-version>:<LIB-version>')
}
```
2. 然后重新同步gradle项目，当你可以在依赖包的列表中找到me.jissee.pilib的这一项，就表明安装成功。   
Then re-sync the gradle project. If you can find the package "me.jissee.pilib" in the dependency list, it means you have successfully installed it.    
