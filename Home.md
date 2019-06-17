只需要运行src/test/com/eagle/generator/Generator这个类的main 方法就可以自动生成从mapper层到service层的代码。
这里controller层的自动生成暂未开始写。

其中主要的是：src/test/resources/generatorConfig.xml这个文件。
还有src/main/resources/generator 这个文件下的freemark的模板文件。


       <plugin type="tk.mybatis.mapper.generator.TemplateFilePlugin">
            <property name="targetProject" value="src/test/java"/>
            <property name="targetPackage" value="test.mappers"/>
            <property name="mapperPackage" value="test.mapper"/>
            <！这是最主要的代码，配置模板文件的路径-->
           <property name="templatePath" value="generator/mapperXml.ftl"/>
            <property name="mapperSuffix" value="Mapper"/>
            <property name="fileName" value="${tableClass.shortClassName}${mapperSuffix}.xml"/>
        </plugin>

具体可以参考官网的解释：[mapper层代码生成的说明](https://github.com/abel533/Mapper/wiki/4.2.codegenerator)




