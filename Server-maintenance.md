## Operation
* Start service: sudo service thingsboard start
* Auto start service: sudo update-rc.d thingsboard enable
* Check Postgres DB: service postgresql status
* Check Cassandra DB: service cassandra status

## Maintenance
* Configuration file: /etc/thingsboard/conf/thingsboard.yml
* Log files: watch tail -f  /var/log/thingsboard/thingsboard.log
* Error log: cat /var/log/thingsboard/thingsboard.log | grep ERROR

## Upgrade
* Backup configuration file: sudo cp /etc/thingsboard/conf/thingsboard.yml /etc/thingsboard/conf/thingsboard.yml.bak2.4.1
* Upgrade instruction: https://thingsboard.io/docs/user-guide/install/upgrade-instructions/#ubuntucentos-18