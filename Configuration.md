1. Create a `.yml` file in an appropriate folder, e.g. `$HOME/.local/metricbot`
2. Add the following content:

```yml
io.github.bmhm.twitter.metricbot:
  debug: false
  consumerkey: ""
  consumersecret: ""
  accesstoken: ""
  accesstokensecret: ""

io.github.bmhm.twitter.metricbot.db:
  url: "jdbc:h2:file:$HOME/.config/metricbot.db;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE"
  user: "sa"
  password: ""
  driver: "org.h2.Driver"
```

3. Replace the missing values with values from the twitter dev tools.
4. Start the bot using `java -Xmx32m -Xquickstart -Dmicronaut.config.files=$HOME/.config/metricbot.yml -jar metricbot.jar`

Done! :)
