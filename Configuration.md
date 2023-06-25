## Run via docker-compose (preferred)

Example `docker-compose.yml` file:
```
version: '3.2'                                                                                                                                                                                                                                                                  
 
services:
  twittermetricbot:
    image: "io.github.bmarwell.twitter.metricbot/twitter-metricbot-app-ol-docker:latest"
    restart: always
    container_name: twittermetricbot
    environment:
      #- "IO_GITHUB_BMARWELL_TWITTER_METRICBOT_H2_DB=jdbc:h2:mem:"
      - "IO_GITHUB_BMARWELL_TWITTER_METRICBOT_H2_DB=jdbc:h2:file:/output/twittermetricbotdb"
      - IO_GITHUB_BMARWELL_TWITTER_METRICBOT_DEBUG=false
      - IO_GITHUB_BMARWELL_TWITTER_METRICBOT_ACCESSTOKEN=<insert_accesstoken>
      - IO_GITHUB_BMARWELL_TWITTER_METRICBOT_ACCESSTOKENSECRET=<secret>
      - IO_GITHUB_BMARWELL_TWITTER_METRICBOT_CONSUMERKEY=<insert_consumerkey>
      - IO_GITHUB_BMARWELL_TWITTER_METRICBOT_CONSUMERSECRET=<insert_secret2>
      - IO_GITHUB_BMARWELL_TWITTER_METRICBOT_ACCOUNTNAME=@metricbot1
    labels:
      - "traefik.enable=true"
      - "traefik.http.middlewares.twittermetricbot-https-redirect.redirectscheme.scheme=https"
      - "traefik.http.middlewares.twittermetricbot-https-redirect.redirectscheme.permanent=true"
      - "traefik.http.routers.twittermetricbot.entrypoints=web"
      - "traefik.http.routers.twittermetricbot.rule=Host(`<insert_host>`)"
      - "traefik.http.routers.twittermetricbot.middlewares=twittermetricbot-https-redirect"
      - "traefik.http.routers.twittermetricbot-secure.entrypoints=web-secure"
      - "traefik.http.routers.twittermetricbot-secure.rule=Host(<insert_host>)"
      - "traefik.http.routers.twittermetricbot-secure.tls.certresolver=le"
      - "traefik.http.routers.twittermetricbot-secure.tls=true"
      - "traefik.http.routers.twittermetricbot-secure.service=twittermetricbot"
      - "traefik.http.services.twittermetricbot.loadbalancer.server.port=9080"
      - "traefik.docker.network=proxy"
    networks:
      - frontend
      - proxy
 
networks:
  proxy:
    external: true
  frontend:
    driver: bridge
```

## Run via docker CLI

## Run as micronaut app (old app from 2021)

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
