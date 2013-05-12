# JSystem Release Notes
## 6.0.00
### New Features
1. Support for Maven projects!<br>
1. Groovy support. JSystem now supports writing tests and system objects in the Groovy language<br>
1. The ReportElement is now synchronized and there is a new service in ReporterHelper that helps to report <br>element from specific originator. This is useful for concurrent reporting.<br>
1. New implementation for the publish event and a new interface for the publishers<br>
1. When switching projects, the user can now select the project root folder and JSystem will automatically find the classes folder.<br>
1. Cli system object supports authentication of SSH sessions by keys. (Thanks for Liel Ran for the contribution).<br>
1. Support for init/flush the reports from the tests JVM. <br>
### Notes
1. JUnit reporter was added to the default reporters in the reporter.classes property.<br/>
1. JSystem code was ported to GitHub<br/>


## 5.7.02
### New Features
1. Support for scenario properties caching for faster scenario loading (experimental)
1. Delete scenario feature (Thanks to Hadar Elbazz for the contribution)
1. Toggle debug mode (Thanks to Or Rubin for the contribution)
1. Faster log zipping
1. Better reporting for loops inside scenarios that are marked as test
### Bug Fixes
1. Bug Fix 3525124: last 'scenario as test' in not shown in report in cli mode. As a blessed side effect the endRun event works now in command line mode.
2. Bug Fix 3554724: 'mark as negative test' doesn't work in 'scenario as test'
### Notes
1. The report server configuration details were moved to the JSystem properties dialog
2. Few changes were made in the third party dependencies


## 5.7.01
### New Features
1. Added JunitReporter. This reporter mimic the behavior of JUnit Ant report The result XML can be read from any CI (Jenkins/Hudson) systems. To use the reporter add it to the property reporter.classes. The XML will be created in the log folder.
### Bug Fixes
1. Bug Fix 3459986: Reports are not created when running tests from IDE <br>
2. Bug Fix 3459990: Test parameters are not shown when running from command line
3. Bug Fix 3462942: Test documentation from the scenario tree doesn't support EOL
4. Bug Fix 3482156: Sometimes test description is not refreshed in scenario tree.
### Notes
1. Added support for Java 7
2. Removed the Selenium libraries from the installation package




5.7.00
New Features
1. Major improvement in the scenario tree performance. 
2. Added test/scenario information view to the tests tree.
3. Added support for AND,OR operators to the tests tree search box
4. Test parameters are now shown as disabled in execution time.
5. The modify file dialog was added to a condition on which the user tries to save scenario with name of an already existing scenario that is in read only state.
Bug Fixes
1. Bug Fix 3434092: Sub scenarios parameters are saved with no reason.


5.6.66
New Features
1. Added ‘reset to default’ feature. User can can revert scenario/test parameters to the default values. (Thanks to Limor Bortman for the patch)
2. Added ‘edit only locally’ feature that allows the user to set scenario to a state on which the scenario is editable only when it is the root scenario. (Thanks to Tomer Gafner for the patch)
3. Scenario user documentation is now saved in the root scenario context, like regular parameter. 
4. Pluggable tabs - User can add custom tabs to the runner.
5. Pluggable publisher - User can add custom publisher to the runner
6. JSystem now returns meaningful error levels on exit. 0 if all tests passes successfully since launching JSystem, 101 if at least one test failed and 102 if at least one test returned warning and no test failed. 


Bug Fixes
1. Fixed the reporter.classes property to search for the real reporters in the system
2. Changed the behaviour of ‘save as’ option. Scenario modifications will not be saved to the original scenario, only to the new scenario.
1. runScenario.bat execution mode is supported again.
Notes
1. scenario.as.test.fail.teminate is now true by default
2. Changed the default JSystem log format pattern from XML to simple string
3. Removed support for the old report server


5.6.65
New Features
1. Added integration with SCM.
Bug Fixes
1. Scenario handling performance improvement- Fixed 3177385
2. Bypass the Swing bug that causes scenarios not to stop in some cases.
Notes
1. UIEventHandler/ValidationHandler interfaces were added to the systemTestCases classes.