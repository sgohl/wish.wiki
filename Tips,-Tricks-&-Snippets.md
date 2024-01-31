
## Docker Entrypoint

Place a file named `docker-entrypoint.sh` in the app folder. It will be executed once at container start, right after the main docker-entrypoint (see `Dockerfile` -> `ENV SPV_ENTRYPOINT` and supervisor service `entrypoint`)

It will be `source`d, so no `+x` needed.

### notes to be sorted

```
#echo FULL URI PATH = ${URIPATH[@]}
#echo GETARGS = ${GETARGS[@]}
```


## SSH `id_rsa` via ENV instead mounted file

1. generate base64 from id_rsa file
```
base64 -w0 id_rsa
```
2. add this string as ENV
3. decrypt base64 via `app/docker-entrypoint.sh`  (also works in plug folder)

```
if [[ ${SSH_IDRSA} ]] && [[ ${SSH_IDFILE} ]]
then
    echo ${SSH_IDRSA} | base64 -d > ${SSH_IDFILE}
    chmod 600 ${SSH_IDFILE}
fi
```