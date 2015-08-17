New ways to use Drone

Drone 2  aiming to provide you better support for:

    extending Drone with new browser life cycles, such as one browser per test suite
    smoother and easier integration with existing and future extensions
    support for Drones bounded to deployments
    and much more

Removing legacy and obsolete code from Drone

Since the Drone project started more than 3 years ago, some of the configuration options has changed and some of the features are now available as part of Arquillian Core.
The following code will be removed from Drone 2.x during the Alpha releases:

    removing support for system properties (now directly available from Arquillian Core)
    using capability based configuration (removing deprecated properties)
    removing support for Selenium 1 and Graphene 1 (following Selenium project)
    changing Drone events to support command pattern and to rely on Drone context
    removing @Deprecated code

## Improvements:


## New features:

## Dropped:
* Selenium 1.0 support

