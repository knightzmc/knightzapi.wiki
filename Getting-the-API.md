### Getting the API

***
KnightzAPI uses [Gradle](https://gradle.org/), a Dependency Management system that makes getting the API, and its dependencies much easier.

**Follow these simple steps to get the API** (KnightzAPI's repository enforces a username and password even for reading artifacts, so the extra details are necessary)
1. Add this repository to your pom.xml or build.gradle

```
maven {                                                                          
    url = 'https://maven-repository-232421.appspot.com/repository/maven-snapshots
    credentials {
        username 'user'
        password 'user'
    }
}

<repository>
		<name>knightzapi</name>
		<url>https://maven-repository-232421.appspot.com</url>
</repository>
```

Maven is a bit trickier and requires an extra step. Go to your {USER_HOME}\.m2\settings.xml and add the following
```
<server>
  <id>knightzapi</id>
  <username>user</username>
  <password>user</password>
</server>
```


2. Add KnightzAPI as a dependency
```
compileOnly 'uk.knightz:knightzapi:1.1-RELEASE'

<dependency>
	<groupId>uk.knightz</groupId>
	<artifactId>knightzapi</artifactId>
	<version>1.1-RELEASE</version>
</dependency>
```
3. You're done! You can now use KnightzAPI in your project

**NOTE: DON'T** shade KnightzAPI into your plugin. It's a plugin itself and needs to be loaded by Bukkit, and won't work if it's not! If you don't want to bundle it with your plugin, use this class to download KnightzAPI!


**Utility Class to download the latest KnightzAPI**
https://gist.github.com/knightzmc/10e148a110f79b0b3bda637a805d4c72