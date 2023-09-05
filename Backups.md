## PostgreSQL

```shell
docker exec akkoma-db-1 pg_dump -Fc -U akkoma akkoma > ~/backups/akkoma.pgdump
```

## Other files

```shell
cp ~/akkoma/config/prod.secret.exs ~/akkoma/config/setup_db.psql  ~/backups/
cp -r ~/akkoma/instance/static/emoji ~/backups/
cp ~/akkoma/.env ~/backups/
cp ~/akkoma/docker-resources/Caddyfile ~/backups/
```

## Upload backup files (Assuming Cloudflare R2)

```shell
DATE=`date "+%y%m%d" -d "9hours"`
ACCOUNT_ID=<<DATA REDACTED>>
PROFILE=r2-backups
aws s3 --profile ${PROFILE} --endpoint-url https://${ACCOUNT_ID}.r2.cloudflarestorage.com --recursive ~/backups s3://backups/${DATE}
rm -rf ~/backups/*
```

## Script and cron

- shell script (backup.sh)

```shell
#!/bin/bash

set -eu

DATE=`date "+%y%m%d" -d "9hours"`
R2_ACCOUNT_ID=<<DATA REDACTED>>
AWSCLI_PROFILE=r2-backups

pushd ~/backups
  mkdir ~/backups/${DATE}
  docker exec akkoma-db-1 pg_dump -Fc -U akkoma akkoma > ~/backups/${DATE}/akkoma.pgdump
  \cp -rf ~/akkoma/config/prod.secret.exs ~/akkoma/config/setup_db.psql  ~/backups/${DATE}/
  \cp -rf ~/akkoma/instance/static/emoji ~/backups/${DATE}/
  \cp -rf ~/akkoma/.env ~/backups/${DATE}/
  \cp -rf ~/akkoma/docker-resources/Caddyfile ~/backups/${DATE}/
  aws s3 --profile ${AWSCLI_PROFILE} --endpoint-url https://${R2_ACCOUNT_ID}.r2.cloudflarestorage.com --recursive ~/backups/${DATE} s3://backups/${DATE}
  rm -rf ~/backups/${DATE}
popd

exit
```

- crontab

```
PATH=/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin

00 18 * * * cd ~/backups && ./backup.sh 2>&1
```
