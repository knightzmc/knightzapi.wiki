### Getting the API

***
KnightzAPI uses [Maven](https://maven.apache.org/), a Dependency Management system that makes getting the API, and its dependencies much easier.

**Follow these simple steps to get the API**

1. Clone this repository. 
2. Run the command `mvn install`, which will install it to your local Maven repository. Make sure you're working directory is the cloned repository (there should be a file called "pom.xml")
3. You're done! You can now add it to your project by adding this to your pom.xml. "artifact" should be either "knightzapifull" or "knightzapinoweb" depending on whether you want the Web API or not.

```
<dependencies>
  ...
  <dependency> 
    <groupId>uk.knightz.knightzapi</groupId>
    <artifactId>artifact</artifactId>
    <version>1.0.8-RELEASE</version>
  </dependency>
  ...
<dependencies>
```