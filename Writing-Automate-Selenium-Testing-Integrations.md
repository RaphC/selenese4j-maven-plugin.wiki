In order to set a end to end testing integration sequence, you can build the following lifecycle :

* Build your generated java test classes with selenese4j-maven-plugin

    	<plugin>
			<groupId>com.github.raphc</groupId>
			<artifactId>selenese4j-maven-plugin</artifactId>  
			<version>1.0</version>
			<configuration>
					<selenese4jConfigurationDirectory>${basedir}/src/it/resources/selenium4j/</selenese4jConfigurationDirectory>
					<scenariiRootDirectory>${basedir}/src/it/resources/selenium</scenariiRootDirectory>
					<testSourceGenerationDirectoryPath>${basedir}/target/generated-it-java</testSourceGenerationDirectoryPath>
					<includePluginDependencies>true</includePluginDependencies>
					<overrideTemplatesDirectoryPath>file:${basedir}/src/it/resources/selenium4j/templates</overrideTemplatesDirectoryPath>
			</configuration>
			<executions>
				<execution>
					<id>generate-selenium-test-sources</id>
					<phase>generate-test-sources</phase>
					<goals>
						<goal>transform</goal>
					</goals>
				</execution>
			</executions>
		</plugin>

* Add generated test directory to the with build-helper-maven-plugin

    	<plugin>
		<groupId>org.codehaus.mojo</groupId>
		<artifactId>build-helper-maven-plugin</artifactId>
		<version>1.7</version>
		<executions>
		        <execution>
		            <phase>generate-test-sources</phase>
		            <goals><goal>add-test-source</goal></goals>
		            <configuration>
		                <sources>
		                    <source>${basedir}/target/generated-it-java</source>
		                </sources>
		            </configuration>
		        </execution>
		    </executions>
		</plugin>

* Configure the maven-failsafe-plugin.<br/> 
If you want to run tests witout order you can simply configure this like that :

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-failsafe-plugin</artifactId>
				<version>2.7.2</version>
				<configuration>
					<reportsDirectory>${basedir}/target/surefire-reports</reportsDirectory>
             		<redirectTestOutputToFile>true</redirectTestOutputToFile>
				</configuration>
				<executions>
					<execution>
						<id>integration-test</id>
						<goals>
							<goal>integration-test</goal>
						</goals>
					</execution>
					<execution>
						<id>verify</id>
						<goals>
							<goal>verify</goal>
						</goals>
					</execution>
				</executions>
			</plugin>

If you want to run tests with the suite order, you will add the `<includes>` tag with the pattern `**/it/**/OrderedTestSuite*` :

			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-failsafe-plugin</artifactId>
				<version>2.7.2</version>
				<configuration>
					<reportsDirectory>${basedir}/target/surefire-reports</reportsDirectory>
	                <includes>
	                    <include>**/it/**/OrderedTestSuite*</include>
	                </includes>
             		<redirectTestOutputToFile>true</redirectTestOutputToFile>
				</configuration>
				<executions>
					<execution>
						<id>integration-test</id>
						<goals>
							<goal>integration-test</goal>
						</goals>
					</execution>
					<execution>
						<id>verify</id>
						<goals>
							<goal>verify</goal>
						</goals>
					</execution>
				</executions>
			</plugin>


* Configure the maven-surefire-plugin to exclude the generated tests classes from the maven _test_ goal.

			<plugin>
	            <groupId>org.apache.maven.plugins</groupId>
	            <artifactId>maven-surefire-plugin</artifactId>
	            <configuration>
	            	<excludes>
				        <exclude>**/it/**</exclude>
				    </excludes>
	            </configuration>
        	</plugin>


* Configure the selenium-maven-plugin to start selenium server before running testing integration.

			<plugin>
				<groupId>org.codehaus.mojo</groupId>
				<artifactId>selenium-maven-plugin</artifactId>
				<version>2.3</version>
				<configuration>
					<port>4400</port>
				</configuration>
				<executions>
	                <execution>
	                    <id>start</id>
	                    <phase>pre-integration-test</phase>
	                    <goals>
	                        <goal>start-server</goal>
	                    </goals>
	                    <configuration>
		                    <systemProperties>
		                    	<file.encoding>UTF-8</file.encoding>
		                    </systemProperties>
		                    <avoidProxy>true</avoidProxy>
		                    <debug>true</debug>
		                    <background>true</background>
		                    <logOutput>true</logOutput> 
		                    <firefoxProfileTemplate>${basedir}/src/it/resources/drivers/firefox/profiles/selenium</firefoxProfileTemplate>
		                </configuration>
	                </execution>
	                <execution>
	                    <id>stop</id>
	                    <phase>post-integration-test</phase>
	                    <goals>
	                        <goal>stop-server</goal>
	                    </goals>
	                </execution>
            	</executions>
			</plugin>
		</plugins>
	</build>
		                    
	<dependencies>
		<dependency>
		    <groupId>org.seleniumhq.selenium.client-drivers</groupId>
			<artifactId>selenium-java-client-driver</artifactId>
		    <version>1.0.2</version>
		</dependency>
		<dependency>
			<groupId>log4j</groupId>
			<artifactId>log4j</artifactId>
		</dependency>
		<dependency>
		    <groupId>junit</groupId>
		    <artifactId>junit</artifactId>
		</dependency>
		<dependency>
			<groupId>commons-io</groupId>
			<artifactId>commons-io</artifactId>
			<version>1.4</version>
		</dependency>
	</dependencies>