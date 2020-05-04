Welcome to the secret-hitler wiki!

This forked is aimed at allowing you to deploy this lovely application.

All deployment guides further on assume that you checked out this repository and have a shell pointed at the root. E.g. like:
```bash
git clone https://github.com/Addono/secret-hitler

cd secret-hitler
```

# Docker Compose

## Basic
```bash
docker-compose up
```

Will give a SH instance accessible at [http://localhost:8080](http://localhot:8080)

## With SSL
To deploy a secure version using SSL we will need certificates. You can create self-signed certificates by running the following command:
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout certs/privkey.key -out certs/fullchain.pem
```
Self-signed certificates will show up as a warning in the browser*. Alternatively you can also supply your own certificates.

Now you can spin up your SH instance by running:
```bash
docker-compose -f docker-compose.ssl.yaml up
```

This will use both port [80](http://localhost) (HTTP) and [443](https://localhost) (HTTPS), where any HTTP request will automatically be redirected to HTTPS.


*Tip: In Chrome you can bypass this by typing `thisisunsafe`.