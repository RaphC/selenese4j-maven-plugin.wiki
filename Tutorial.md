# Description
This section describes how to set up selenese4j-maven-plugin.

# Step by step

Add selenese4j-maven-plugin declaration to your pom
     	
<build>
    

		<plugins>
			<plugin>
				<groupId>com.github.raphc</groupId>
				<artifactId>selenese4j-maven-plugin</artifactId>
				<version>1.0-SNAPSHOT</version>
				<configuration>
     <selenese4jConfigurationDirectory>${basedir}/src/test/resources/plugin-conf/config</selenese4jConfigurationDirectory>
	<scenariiRootDirectory>${basedir}/src/test/resources/plugin-conf/scenarii</scenariiRootDirectory>
	<testSourceGenerationDirectoryPath>${basedir}/target/generated-it-java</testSourceGenerationDirectoryPath>
				</configuration>
			</plugin>
		</plugins>
	</build>
