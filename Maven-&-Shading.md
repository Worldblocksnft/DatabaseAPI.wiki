This section of the Wiki covers the maven details for this API. \
Jitpack currently isn't compatible with Java 18 built apis. So you'll have to put it into your local maven directory. \
To shade this API, you must include the repository, the dependency as shown as well as the shade plugin settings. \
**ALTERNATIVELY: You can run this plugin locally, and use DatabaseAPI.getInstance() and DatabaseAPI.instantiateGlobally() to use it.** \
[![](https://jitpack.io/v/Worldblocksnft/DatabaseAPI.svg)](https://jitpack.io/#Worldblocksnft/DatabaseAPI)
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```
```xml
<dependency>
    <groupId>com.github.Worldblocksnft</groupId>
    <artifactId>DatabaseAPI</artifactId>
    <version>main</version>
</dependency>
```
```xml
<plugin>
     <groupId>org.apache.maven.plugins</groupId>
     <artifactId>maven-shade-plugin</artifactId>
     <version>3.2.4</version>
     <configuration>
         <relocations>
              <relocation>
                   <pattern>net.worldblocks.libs</pattern>
                   <shadedPattern>[enter location here]</shadedPattern>
              </relocation>
         </relocations>
         <artifactSet>
              <includes>
                   <include>**</include>
              </includes>
         </artifactSet>
     </configuration>
     <executions>
         <execution>
             <phase>package</phase>
                 <goals>
                      <goal>shade</goal>
                 </goals>
                 <configuration>
                     <createDependencyReducedPom>false</createDependencyReducedPom>
                 </configuration>
         </execution>
    </executions>
</plugin>
```