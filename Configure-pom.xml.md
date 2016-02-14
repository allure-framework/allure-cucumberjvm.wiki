Since version 1.5 you should follow next mandatory points:
* Use Junit>=4.12
* Use maven-surefire-plugin 2.18.1 version only.
* Setup parallel execution even if you do not use it (in this case just set threadCount to 1).
  ** You should never change forkCount=1 and reuseForks=true parameters!

Sample configuration:
```
 <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.18.1</version>
                <configuration>
                    <!--parallel execution configuration START--> 
                    <parallel>classes</parallel>
                    <threadCount>8</threadCount><!-- Change only this parameter -->
                    <forkCount>1</forkCount>
                    <reuseForks>true</reuseForks>
                    <!--parallel execution configuration END-->               
                    <includes>
                        <include>**/*Test.java</include>
                    </includes>
                    <testFailureIgnore>false</testFailureIgnore>
                    <argLine>
                        -javaagent:${settings.localRepository}/org/aspectj/aspectjweaver/${aspectj.version}/aspectjweaver-${aspectj.version}.jar
                    </argLine>
                    <properties>
                        <property>
                            <name>listener</name>
                            <value>ru.yandex.qatools.allure.cucumberjvm.AllureRunListener</value>
                        </property>
                    </properties>
                </configuration>
                <dependencies>
                    <dependency>
                        <groupId>org.aspectj</groupId>
                        <artifactId>aspectjweaver</artifactId>
                        <version>${aspectj.version}</version>
                    </dependency>
                </dependencies>
            </plugin>
```