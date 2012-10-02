Chapters

## Plugin configuration

* selenese4jConfigurationDirectory : ${basedir}/src/it/resources/selenium4j/
* scenariiRootDirectory : ${basedir}/src/it/resources/selenium
* testSourceGenerationDirectoryPath : ${basedir}/target/generated-it-java
* overrideTemplatesDirectoryPath : file:${basedir}/src/it/resources/selenium4j/slimpay-templates



## Generation configuration
The customization of generation is defined in the `selenese4j.properties` file

## Customizing generation 
You can customized source generation by writing your own Velocity templates. The customized templates can be provided through an external directory or through a jar file added to the classpath

### External directory reference
In order to process generation with external velocity template you have to :<br />
1. Define the `overrideTemplatesDirectoryPath` attribute which has to be started by 'file:' prefix (e.g : file:${basedir}/P:/TMP/selenium4j/slimpay-templates)<br />
2. Locates The customized templates under this directory and name them :<br />
* junit-ordered-test-suite.vm for `OrderTestSuite.java` file generation<br />
* junit-selenium-test-class.vm for `XXXXTestCase.java` file generation<br />

If the `overrideTemplatesDirectoryPath` is defined but no templates with the previous name are found, the default templates will be used.

### Classpath reference


## Scenario Internationalisation 
### Defining locale
### Adding messages sources
### Referencing message key into scenario
### Handling message value tokenized


## Inject java snippet
### Writing java snippet into scenario