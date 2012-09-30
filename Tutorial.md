# Description
This section describes how to set up selenese4j-maven-plugin.

# Step by step

1. Add selenese4j-maven-plugin declaration to your pom

	    	
    	<build>
		<plugins>
			<plugin>
				<groupId>com.github.raphc</groupId>
				<artifactId>selenese4j-maven-plugin</artifactId>
				<version>1.0-SNAPSHOT</version>
				<configuration>
				<selenese4jConfigurationDirectory>${basedir}/src/main/resources/selenium/config</selenese4jConfigurationDirectory>
				<scenariiRootDirectory>${basedir}/src/main/resources/selenium/html/scenarii</scenariiRootDirectory>
				<testSourceGenerationDirectoryPath>${basedir}/target/generated-it-java</testSourceGenerationDirectoryPath>
				</configuration>
			</plugin>
		</plugins>
	</build>

selenese4jConfigurationDirectory : The plugin extra configuration directory<br/>
scenariiRootDirectory : Path where your scenarii are stored.<br/>
testSourceGenerationDirectoryPath : the generated path where Junit classes will be written.<br/>

2. Add your selenium html scenario into the `scenariiRootDirectory` under a directory.
e.g  : /src/main/resources/selenium/html/scenarii/**myproject**/**myhtml-selenium-scenario.html**<br/>

3. Add/Create a `selenese4j.properties` file under the  /src/main/resources/selenium/html/scenarii/**myproject**/ directory
4. Edit file and add the following keys :
    
	    	
    	# scenario generation disabled list. If empty, all of the scenario file will be transformed
    	scenarii.generation.disabled=
    		    
    	# fournit la locale dans laquelle seront traduites les cles de type ${messages.xxxxxxx}
    	# default en_GB
    	i18n.messages.locale=en_GB
    	#i18n.messages.locale=fr_FR
    	
    	#Base java source package
    	basedTestsSourcesPackage=com.github.raphc.maven.plugins.selenese4j.test
    
    	# cle de template velocity
    	template.global.seleniumServerHost=localhost
    	template.global.seleniumServerPort=4400
    	template.global.browserDrivers=*firefox
    	template.global.token3=token3_value
    	
    	#cle de substitution html
    	template.CallPageTestCase.token4=token4_value
    	substitute.CallPageTestCase.token5=token5_value

