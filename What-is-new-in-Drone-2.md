## New features & Improvements:

* Extending Drone with new browser scopes:
    * *Class scope* - Drone will be prepared in BeforeClass phase and destroyed in AfterClass phase, resulting in one instance for all tests.
    * *Method scope* - Drone will be prepared in Before phase and destroyed in After phase, resulting in fresh
instance of drone for every test.
    * *Deployment* - Drone will be prepared in BeforeClass phase and destroyed in BeforeUnDeploy phase, resulting in a one instance for all tests belonging to a deployment.
* Support for @Deployment based scopes for Droidium and iOSium containers
* Smoother and easier integration with existing and future extensions
* Possibility of disabling/enabling nativeEvents via arquillian.xml for FirefoxDriver
* Support for ChromeOptions
* In case that Callable instantiation times out, Drone emits a better message
* Changed Drone events to support command pattern and to rely on Drone context


## Dropped:
* Support for Selenium 1 and Graphene 1
* Android and iOS Drivers
* Support for system properties (now directly available from Arquillian Core)
* Removed code marked as @Deprecated
* Removed capability based configuration (removed deprecated properties)
