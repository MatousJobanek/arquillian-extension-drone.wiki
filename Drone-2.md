
    
    changing Drone events to support command pattern and to rely on Drone context

## Improvements:
* In case that Callable instantiation times out, Drone emits a better message



## New features:
* Support for @Deployment based scopes for Droidium and iOSium containers

* Extending Drone with new browser life cycles:
    * Class life cycle
* such as one browser per test suite
* Smoother and easier integration with existing and future extensions
* Support for Drones bounded to deployments
* and much more


## Dropped:
* Support for Selenium 1 and Graphene 1
* Removed code marked as @Deprecated
* Support for system properties (now directly available from Arquillian Core)
* Removed capability based configuration (removed deprecated properties)