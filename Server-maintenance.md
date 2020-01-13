## Operation
Set auto start
* sudo update-rc.d postgresql enable
* sudo update-rc.d cassandra enable
* sudo update-rc.d thingsboard enable

Check server status
* service postgresql status
* service cassandra status
* service thingsboard status

Start services
* sudo service postgresql start
* sudo service cassandra start
* sudo service thingsboard start

## Maintenance
* Configuration file: /etc/thingsboard/conf/thingsboard.yml
* Log files: watch tail -f  /var/log/thingsboard/thingsboard.log
* Error log: cat /var/log/thingsboard/thingsboard.log | grep ERROR

## Upgrade
* Backup configuration file: sudo cp /etc/thingsboard/conf/thingsboard.yml /etc/thingsboard/conf/thingsboard.yml.bak2.4.1
* Upgrade instruction: https://thingsboard.io/docs/user-guide/install/upgrade-instructions/#ubuntucentos-18