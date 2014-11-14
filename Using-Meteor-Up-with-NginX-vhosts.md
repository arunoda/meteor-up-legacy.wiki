# Setup of NginX vhost for Meteor
Using Meteor Up to deploy your app.

## Configuration for an NginX vhost
``` /etc/nginx/sites-enabled/mycustomappname.com.conf ```
```
server {
  listen                *:80;

  server_name           mycustomappname.com;

  access_log            /var/log/nginx/app.dev.access.log;
  error_log             /var/log/nginx/app.dev.error.log;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_read_timeout 90;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header X-Forwarded-For $remote_addr;
  }
}
```

## mup.json environment settings
```js
"env": {
  "PORT": "3000", // The port you want to bind to on your server.
  "UPSTART_UID": "meteoruser", // The user you want to run meteor as.
  "ROOT_URL": "http://mycustomappname.com"
},
```

## Setup Node.js, MongoDB, upstart etc for your app
```js
mup setup
```

## Deploy your app
```js
mup deploy
```

## Dynamic vhost? is it possible?
- Anyone? I'd love this feature!