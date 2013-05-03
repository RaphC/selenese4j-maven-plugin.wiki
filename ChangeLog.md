## Release 2.0 (May 02, 2013)
* [SLN4J#27] Only one template can be overriden. The default one will be used if it's not found into the template directory
* [SLN4J#26] Specified locale into the function tests cases
* [SLN4J#17] Added javadoc
* Added doubleClick selenium and webDriver supports

## Release 1.9 (April 26, 2013)
* [SLN4J#18] Added A new Mojo which transform HTML to WebDriver JUnit Test Case.
* [SLN4J#21] Upgraded selenium-java version to 2.31.0
* [SLN4J#25] Fixed plugin build failure with maven 2.2.1.
* [SLN4J#28] Added a new parameter outputEncoding to specify the generated source encoding.

## Release 1.8 (February 28, 2013)
* [SLN4J#16] Supports multiples suite file into the same directory. The suite file can be identified by a regex value set from the maven task configuration.

## Release 1.7 (November 26, 2012)
* [SLN4J#14] Normalized java test class names from the html file names.
* [SLN4J#13] Fixed wrong 'pause' command conversion. 
* [SLN4J#11] Removed the final comma from the tests classes declaration in @SuiteClasses annotation.  

## Release 1.6 (November 13, 2012)
* [SLN4J#12] Added control on the basedTestsSourcesPackage property value and on the directory name which stored the html files
* [SLN4J#10] The plugin ignores the unmapped elements found in the html files

## Release 1.5 (November 7, 2012)
* [SLN4J#9] Use of selenese4j function mishandled in tokenzed labels
* Updated plugin configuration for unit tests

## Release 1.4 (October 11, 2012)
* [SLN4J#2] Fixed wrong generation with XXXXNotPresent command
 
## Release 1.3 (October 10, 2012)
* Added pre-defined functions loading extension policy
* Extracted API to selenese4j-maven-plugin-api lib 1.0

## Release 1.2 (October 9, 2012)
* [SLN4J#1] Fixed complete erasure of value and target when pre-defined function processor works
* Added dateadd(day,locale,format) function

## Release 1.1 (October 9, 2012)
* Removed @author tag from default velocity template
* Added pre-defined functions features
* Added now(), now(format) and now(locale,format) functions

## Release 1.0 (October 4, 2012)
Initial release