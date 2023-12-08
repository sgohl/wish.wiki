Welcome to the wish wiki!

Here are the docs ...

### Limitations

## Setup new Project

1. Create empty project folder and fetch minimal/bare app skeleton
```
docker run --rm -v ${PWD}:/app ghcr.io/sgohl/wish:main bash -c 'cp -Rfv /www/app /app ; chmod -R 777 /app'
```

2. Use this example `compose.yml` to begin
```
version: '2.4'

x-image: &IMAGE "ghcr.io/sgohl/wish:main"
x-appname: &APPNAME "myapp"
  
services:

  *APPNAME:
    container_name: *APPNAME
    stop_signal: "9"
    image: *IMAGE
    volumes:
      - ./app:/www/app
    ports:
      - "80:80"
      - "5000:5000"
    environment:
      APPNAME: "*APPNAME"
    #env_file:
      #- .env
```
