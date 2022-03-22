Open your pom.xml and then:
- Add repository from URL "https://maven.floatationdevice.vip/"<br>
After that the file will look like this:
```XML
...
    <repositories>
        <repository>
            ...
        </repository>
        <repository>
            ...
        </repository>
        <repository>
            <id>floatationdevice</id>
            <url>https://maven.floatationdevice.vip/</url>
        </repository>
    </repositories>
...
```
- Add vip.floatationdevice.guilded4j as dependency<br>
After that the file will look like this:
```XML
...
    <dependencies>
        <dependency>
            ...
        </dependency>
        <dependency>
            ...
        </dependency>
        <dependency>
            <groupId>vip.floatationdevice</groupId>
            <artifactId>guilded4j</artifactId>
            <version>1.0-SNAPSHOT3</version>
        </dependency>
    </dependencies>
...
```