Open your pom.xml and then:
1. Add repository from URL "https://maven.floatationdevice.vip/"<br>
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
2. Add vip.floatationdevice.guilded4j as dependency<br>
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
            <version>1.0-SNAPSHOT6</version>
        </dependency>
    </dependencies>
...
```
3. Re-import to start using Guilded4J

NOTE: You can browse the ~fake~ Maven repository by browsing https://github.com/MCUmbrella/maven. (The repository will be migrated to Maven Central after the bot API's public release)
