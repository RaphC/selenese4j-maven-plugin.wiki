Chapters

## Plugin configuration

* selenese4jConfigurationDirectory : ${basedir}/src/it/resources/selenium4j/
* scenariiRootDirectory : ${basedir}/src/it/resources/selenium
* testSourceGenerationDirectoryPath : ${basedir}/target/generated-it-java
* overrideTemplatesDirectoryPath : file:${basedir}/src/it/resources/selenium4j/slimpay-templates

The `XXXXTestCase` and `OrderTestSuite` customized templates have to be named :
* junit-ordered-test-suite.vm for `OrderTestSuite.java` file generation
* junit-selenium-test-class.vm for `XXXXTestCase.java` file generation

## Generation configuration
The customization of generation is defined in the `selenese4j.properties` file

## Scenario Internationalisation 
### Defining locale
### Adding messages sources
### Referencing message key into scenario
### Handling message value tokenized


## Inject java snippet
### Writing java snippet into scenario