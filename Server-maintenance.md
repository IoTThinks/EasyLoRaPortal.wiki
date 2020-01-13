## Operation
* Start service: sudo service thingsboard start
* Auto start service: sudo update-rc.d thingsboard enable

## Maintenance
* Configuration file: /etc/thingsboard/conf/thingsboard.yml
* Log files: watch tail -f  /var/log/thingsboard/thingsboard.log
* Error log: cat /var/log/thingsboard/thingsboard.log | grep ERROR

## Upgrade
* Upgrade instruction: https://thingsboard.io/docs/user-guide/install/upgrade-instructions/#ubuntucentos-18