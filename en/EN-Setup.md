To run the plugin you need the Spigot Server File, a MariaDB and the plugin JAR File.

#### Jar file into the plugin folder
To install MC-Social on your server, download the JAR file from Bukkit or Github

Download the Jar file on your server into the plugin directory

#### Database Config File

Create a subortner MinecraftSocial in the folder plugin. Create here a new file with the name config.yml

The file must contain the following database information:

```yaml
mysql:
  address: 192.178.178.20
  port: 3306
  username: root
  password: 1234
  database: mcstest
```

An example file can be found in the resource folder of the github project.

At the next start the plugin will be loaded and connects to the database. At startup all required database tables are created automatically.

You can find further instructions in the Github project's Wiki.