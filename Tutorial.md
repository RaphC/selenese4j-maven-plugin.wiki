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
				<overrideTemplatesDirectoryPath>file:${basedir}/src/it/resources/selenium4j/slimpay-templates</overrideTemplatesDirectoryPath>
				</configuration>
			</plugin>
		</plugins>
	</build>

* selenese4jConfigurationDirectory : The plugin extra configuration directory<br/>
* scenariiRootDirectory : Path where your scenarii are stored.<br/>
* testSourceGenerationDirectoryPath : the generated path where Junit classes will be written.<br/>
* overrideTemplatesDirectoryPath : the directory where customized templates are stored.<br />

2. Add your selenium html scenario into the `scenariiRootDirectory` under a directory. (e.g  : /src/main/resources/selenium/html/scenarii/**myproject**/**myhtml-selenium-scenario.html**)<br/>
Here is a sample of content :<br/>

	    	
    	<?xml version="1.0" encoding="UTF-8"?>
    	<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
    	<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
    	<head profile="http://selenium-ide.openqa.org/profiles/test-case">
    	<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
    	<title>Call Login Page</title>
    	</head>
    	<body>
    	<table cellpadding="1" cellspacing="1" border="1">
    	<thead>
    	<tr><td rowspan="1" colspan="3">Call Login Page</td></tr>
    	</thead>
    	<tbody>
    	<tr>
    		<td>open</td>
    		<td>login.html</td>
    		<td></td>
    	</tr>
    	<tr>
    		<td>waitForPageToLoad</td>
    		<td>5000</td>
    		<td></td>
    	</tr>
    	<tr>
    		<td>assertTextPresent</td>
    		<td>${messages.form.loginText}</td>
    		<td>true</td>
    	</tr>
    	<tr>
    		<td>assertTitle</td>
    		<td>${messages.page.title}</td>
    		<td>true</td>
    	</tr>
    	<tr>
    		<td>{@snippet:java String popupID =selenium.getEval("{var windowId; for(var x in selenium.browserbot.openedWindows ) {windowId=x;} }");
    		selenium.waitForPopUp(popupID, "90000");selenium.selectWindow(popupID);selenium.windowFocus(); @snippet}
    		</td>
    		<td></td>
    		<td></td>
    	</tr>
    	
    	</tbody></table>
    	</body>
    	</html>

3. Add/Create a `selenese4j.properties` file under the  /src/main/resources/selenium/html/scenarii/**myproject**/ directory
4. Edit file and add the following keys :
    
	    	
    	# scenario generation disabled list. If empty, all of the scenario file will be transformed
    	scenarii.generation.disabled=
    		    
    	# fournit la locale dans laquelle seront traduites les cles de type ${messages.xxxxxxx}
    	# default en_GB
    	i18n.messages.locale=en_GB
    	
    	#Base java source package
    	basedTestsSourcesPackage=org.mycompany.myproject.selenese4j.unit.test
    
    	# cle de template velocity
    	template.global.seleniumServerHost=localhost
    	template.global.seleniumServerPort=4400
    	template.global.browserDrivers=*firefox
    	template.global.appBaseUrl=http://localhost/my-project-context-root/
    	
4. Add a html suite file under the  /src/main/resources/selenium/html/scenarii/**myproject**/ directory
5. Edit the file and declare the html scenario you want to convert into `testSourceGenerationDirectoryPath`<br/>
Here is an example
    
	    	

    	<?xml version="1.0" encoding="UTF-8"?>
    	<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
    	<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
    	<head>
    	  <meta content="text/html; charset=UTF-8" http-equiv="content-type" />
    	  <title>Test Suite</title>
    	</head>
    	<body>
    	<table id="suiteTable" cellpadding="1" cellspacing="1" border="1" class="selenium"><tbody>
    	<tr><td><b>Test Suite</b></td></tr>
    	<tr><td><a href="./myhtml-selenium-scenario.html">MySeleniumTestCase</a></td></tr>
    	</tbody></table>
    	</body>
    	</html>

6. Execute the plugin with the following command :  mvn clean test-compile<br/>
The generated Java test classe `MySeleniumTestCase.java` looks like : 
    
	    	

    	package org.mycompany.myproject.selenese4j.unit.test.**myproject**;
    	
    	import java.io.BufferedReader;
    	import java.io.File;
    	import java.io.IOException;
    	import java.io.InputStreamReader;
    	import java.net.URL;
    	import java.util.regex.Pattern;
    	
    	import org.apache.log4j.Logger;
    	import org.junit.AfterClass;
    	import org.junit.Assert;
    	import org.junit.Before;
    	import org.junit.BeforeClass;
    	import org.junit.Test;
    	
    	import com.thoughtworks.selenium.*;
    	
    	public class MySeleniumTestCase {
    	
    		private static Logger logger = Logger.getLogger(MySeleniumTestCase.class);
    		private static Selenium selenium;
    	    
    		@BeforeClass
    		public static void setUp() throws Exception {
    	    	selenium = new DefaultSelenium("localhost",4400, "*firefox", "http://localhost/my-project-context-root/");
    			selenium.start();
    			selenium.windowMaximize();
    		}
    	  
    		@Test
    		public void test() throws Exception {
    	    	
    			selenium.open("login.html");
    			selenium.waitForPageToLoad("5000");
    			Assert.assertTrue("To access your session, please log in. ",selenium.isTextPresent("To access your session, please log in. "));
    			Assert.assertEquals("Titile","Titile", selenium.getTitle());
    			String popupID =selenium.getEval("{var windowId; for(var x in selenium.browserbot.openedWindows ) {windowId=x;} }");
    			selenium.waitForPopUp(popupID, "90000");selenium.selectWindow(popupID);selenium.windowFocus();
    		}
    	  
    		@AfterClass
    		public static void tearDown() throws Exception {
    			if(selenium != null){
    				selenium.stop();
    				selenium = null;
    			}
    		}
    		
    	  
    	}



# Adding your generated java test classes to your build

