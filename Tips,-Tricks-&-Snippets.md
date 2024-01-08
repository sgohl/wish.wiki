
## Docker Entrypoint

Place a file named `docker-entrypoint.sh` in the app folder. It will be executed once at container start, right after the main docker-entrypoint (see `Dockerfile` -> `ENV SPV_ENTRYPOINT` and supervisor service `entrypoint`)

### notes to be sorted

```
#echo FULL URI PATH = ${URIPATH[@]}
#echo GETARGS = ${GETARGS[@]}
```