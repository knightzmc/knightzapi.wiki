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


**Updater Class to download or update KnightzAPI**
_Put something like this in your onEnable()_
```
if (getServer().getPluginManager().getPlugin("KnightzAPI") == null) {
			getLogger().warning("KnightzAPI not found - downloading now!");
			Updater.updateKnightzAPI(this);
			getPluginLoader().disablePlugin(this);
		}
```

```
public class Updater {

    public static void updateKnightzAPI(Plugin yourPlugin) {
        try {
            URL gitHubURL = new URL("https://api.github.com/repos/knightzmc/knightzapi/releases/latest");
            HttpURLConnection connection = (HttpURLConnection) gitHubURL.openConnection();
            connection.setRequestMethod("GET");
            if (connection.getResponseCode() == 200) {
                BufferedReader in = new BufferedReader(new InputStreamReader(connection.getInputStream()));
                String content = in.lines().collect(Collectors.joining());
                in.close();
                connection.disconnect();
                JsonParser parser = new JsonParser();
                JsonElement parsed = parser.parse(content);
                String releaseURL = parsed.getAsJsonObject().get("url").getAsString() + "/knightzapi.jar";
                URL release = new URL(releaseURL);
                ReadableByteChannel releaseByteChannel = Channels.newChannel(release.openStream());
                File knightzAPIFile = new File(yourPlugin.getDataFolder(), "knightzapi.jar");
                //If it exists but has not been loaded assume it is corrupt
                if (knightzAPIFile.exists()) {
                    knightzAPIFile.delete();
                }
                FileOutputStream outputKA = new FileOutputStream(knightzAPIFile);
                FileChannel channel = outputKA.getChannel();
                channel.transferFrom(releaseByteChannel, 0, Long.MAX_VALUE);
                Logger logger = yourPlugin.getLogger();
                logger.info("----------------------------------------------------------------");
                logger.info("KnightzAPI successfully downloaded! You should restart your server to enable the plugin.");
                logger.info("/reload or plugin managers are not supported in this context.");
                logger.info(yourPlugin.getName() + " will not be enabled until the server is reloaded");
                logger.info("----------------------------------------------------------------");
            } else {
                throw new RuntimeException(yourPlugin.getName() + " failed to update KnightzAPI! GitHub returned code " + connection.getResponseCode());
            }
        } catch (IOException e) {
            throw new RuntimeException(yourPlugin.getName() + " failed to update KnightzAPI! Reason: " + e.getMessage());
        }
    }
}
```