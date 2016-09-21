1. <a href="#what">What Is Cify Runner?</a>
1. <a href="#usage">How To Use Cify Runner</a>
1. <a href="#parameters">Available parameters in Cify Runner</a>

<a name="what" />
## What Is Cify Runner?

Cify Runner is part of a open source test automation framework called Cify. Runner is responsible for parameters management and test configuration.

<a name="usage" />
## How To Use Cify Runner

### Installation
Add Gradle dependency to your project as following:

``` 
apply plugin: 'cify-runner'

buildscript {
    repositories {
        mavenCentral()
        maven {
            url "http://fobsolutions.bintray.com/io.cify"
        }
    }
    dependencies {
        classpath('io.cify:cify-runner:1.0.0')
    }
}
```
----------

### Gradle tasks

We have created 3 default tasks:

- cucumber
- help
- parameters

Cucumber task collects parameters and devices and generates task from each feature file and each device and triggers tests.

Help task is to show options inside console. Prints all the parameters and helping information to console.

Setup parameters task collects all the information from properties file, command line, defaults, devices and holds them as plugin extension (saves full capabilities list as a JSON file in build/cify/parameters/).

### Capabilities usage
  
   Here you can find information about running tests with and without capabilities file.

##### Usable capabilities:

* chrome
* safari
* opera
* firefox
* android
* internetexplorer
* ipad
* iphone
* phantomjs
* edge

##### With capabilities file:

   Every capability parameter will be added to DesiredCapability object.
   Every capability will be executed with all the tests provided.

   Every capability MUST HAVE two parameters:
   
   1. capability - system will use this to generate default desired capability for device.
                   See available capabilities on "Usable capabilities" section.
   2. deviceId - system will use this to execute tests on devices

   User can add as many additional parameters as needed (like in 3. capability object)
   and they will be added to DesiredCapability object.

   Valid capability file structure:
```
   {
     "capabilities": [
       {
         "capability": "chrome",
         "capabilityId": "localChrome"
       },
       {
         "capability": "firefox",
         "capabilityId": "localFirefox"
       },
       {
         "capability": "safari",
         "capabilityId": "safari",
         "custom": "customValue",
         "customParam2": "Cify"
       }
     ]
   }
```

   There is a possibility to execute only certain capabilities from list
   by selecting capabilities with capabilityId.

   Example:
  > ./gradlew cucumber -PdesiredCapabilities=capabilityId:localChrome

  > ./gradlew cucumber -PdesiredCapabilities=capability:chrome

  > ./gradlew cucumber -PdesiredCapabilities=platform:ios
   
##### Without file:

   There is a possibility to run tests without capabilities list.
   For that user can add -PdesiredCapabilities parameter to task with search parameter.
   Every capability will be executed with all the tests provided.
   
   If search parameters match with more than one capability from list, then all of the matches will be used.
   If none of the capabilities matched then user will receive an error.

   Example:
  > ./gradlew cucumber -PdesiredCapabilities=capabilityId:localChrome

   If user does not provide capabilities JSON and capabilities parameter then tests are triggered
   with every default capability.
   
##### Examples

Running with local chrome and firefox in with two tests in parallel
> gradle cucumber -PdesiredCapabilities=someTag:capabilityType -Pthreads=2

----------

<a name="parameters" />
## Available parameters in Cify Runner

There are more than different configuration options in Cify Runner.

| Parameter | Description | Values |
| :-------: | :---------: | :-----:|
| threads |Specify number of parallel threads. Default 1 | integers |
| env | Environment name to use. Properties file name. Valid file name structure is env-demo.properties | demo |
| capabilitiesFilePath | Capabilities JSON file path. Defaults to capabilities.json | capabilities file name |
|extraCaps|Map of DesiredCapabilities to add to every capability in list|param=value1&param2=value2...|
|desiredCapabilities |Search parameter for getting capabilities|capabilityId:chrome|
|remoteUrl| Remote URL to every capability (all drirvers will be RemoteWebDrivers) | URL |
|glueDirs|Set a package to search step definitions from|Path to steps|
|featureDirs|Set a package to search feature files|Path to package|
|tags|Run features/scenarios with certain tag only|@-to include, ~@ to exclude|
|cucumberPlugins|Register a cucumber plugins|Path to formatter class|
|dryRun|Execute a test dry run without actually executing tests. Defaults to false|true,false|
|strict|Strict mode, fail if there are pending or skipped tests. Defaults to false|true,false|
|monochrome|Format output in single color. Defaults to false|true,false|
|ignoreFailures|Whether to cause a build failure on any test failures.|true,false|

----------
