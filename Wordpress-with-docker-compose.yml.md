Following is an actual example of (Wund Expertin Plus)[https://wundexpertinplus.ch]

```yaml
version: "3.4"

services:
  db:
    image: mariadb
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    healthcheck:
      # TODO: Test which is better
      test: ["CMD", "mysqladmin", "ping", "--user=${DB_USERNAME}", "--password=${DB_PASSWORD}"]
      #test: mysqladmin -u${DB_USERNAME:-root} --password=${DB_PASSWORD} --silent ping >/dev/null || exit 1
      interval: 10s
      timeout: 5s
      retries: 3
    restart: always
    networks:
      - internal
    volumes:
      - ./database:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_USER: ${DB_USERNAME}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ${DB_DATABASE}

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    restart: always
    depends_on:
      - db
    networks:
      - internal
      - traefik_proxy
    dns:
      - 1.1.1.1
      - 1.0.0.1
    environment:
      UPLOAD_LIMIT: 100M
    labels:
      - traefik.enable=true

      - traefik.http.routers.phpmyadmin_example0.entrypoints=http
      - traefik.http.routers.phpmyadmin_example0.rule=Host(`${PHPMYADMIN_URL}`)
      - traefik.http.routers.phpmyadmin_example0.middlewares=to_https

      - traefik.http.routers.phpmyadmin_example.entrypoints=https
      - traefik.http.routers.phpmyadmin_example.rule=Host(`${PHPMYADMIN_URL}`)
      - traefik.http.routers.phpmyadmin_example.tls=true
      - traefik.http.routers.phpmyadmin_example.tls.certresolver=le

  php:
    image: d3strukt0r/wordpress-php
    healthcheck:
      start_period: 30s
    restart: always
    networks:
      - internal
    dns:
      - 1.1.1.1
      - 1.0.0.1
    depends_on:
      - db
    volumes:
      - ./wp-content:/app/wp-content:ro
      #- ./uploads:/app/wp-content/uploads:ro
    environment:
      DB_USER: ${DB_USERNAME}
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: ${DB_DATABASE}
      DB_TABLE_PREFIX: ex_
      WP_AUTH_KEY: ${WP_AUTH_KEY}
      WP_SECURE_AUTH_KEY: ${WP_SECURE_AUTH_KEY}
      WP_LOGGED_IN_KEY: ${WP_LOGGED_IN_KEY}
      WP_NONCE_KEY: ${WP_NONCE_KEY}
      WP_AUTH_SALT: ${WP_AUTH_SALT}
      WP_SECURE_AUTH_SALT: ${WP_SECURE_AUTH_SALT}
      WP_LOGGED_IN_SALT: ${WP_LOGGED_IN_SALT}
      WP_NONCE_SALT: ${WP_NONCE_SALT}

  web:
    image: d3strukt0r/wordpress-nginx
    healthcheck:
      start_period: 30s
    restart: always
    networks:
      - internal
      - traefik_proxy
    depends_on:
      - php
    volumes:
      - ./wp-content:/app/wp-content:ro
      #- ./uploads:/app/wp-content/uploads:ro
    labels:
      - traefik.enable=true

      # Redirect to HTTPS
      - traefik.http.routers.example0.entrypoints=http
      - traefik.http.routers.example0.rule=Host(`example.com`) || Host(`examepl.com`) || Host(`exampel.com`)
      - traefik.http.routers.example0.middlewares=to_https

      # Redirect to main domain
      - traefik.http.routers.example1.entrypoints=https
      - traefik.http.routers.example1.rule=Host(`examepl.com`) || Host(`exampel.com`)
      - traefik.http.routers.example1.tls=true
      - traefik.http.routers.example1.tls.certresolver=le
      - traefik.http.routers.example1.middlewares=redirect-to-example
      - traefik.http.middlewares.redirect-to-example.redirectregex.regex=^https:\/\/([^\/]*)\/(.*)
      - traefik.http.middlewares.redirect-to-example.redirectregex.replacement=https://example.com/$${2}

      # Main site
      - traefik.http.routers.example.entrypoints=https
      - traefik.http.routers.example.rule=Host(`example.com`)
      - traefik.http.routers.example.tls=true
      - traefik.http.routers.example.tls.certresolver=le

networks:
  internal:
    external: false
  traefik_proxy:
    external: true
```

And a `.env` file to store critical data

```shell
DB_ROOT_PASSWORD=!change_me!
DB_USERNAME=appUser
DB_PASSWORD=!change_me!
DB_DATABASE=appDb

PHPMYADMIN_URL=phpmyadmin.example.com

WP_AUTH_KEY=!change_me!
WP_SECURE_AUTH_KEY=!change_me!
WP_LOGGED_IN_KEY=!change_me!
WP_NONCE_KEY=!change_me!
WP_AUTH_SALT=!change_me!
WP_SECURE_AUTH_SALT=!change_me!
WP_LOGGED_IN_SALT=!change_me!
WP_NONCE_SALT=!change_me!
```