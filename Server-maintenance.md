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
* Purge data: https://github.com/thingsboard/thingsboard/issues/647

## Upgrade
* Release notes: https://github.com/thingsboard/thingsboard/releases
* Backup configuration file: sudo cp /etc/thingsboard/conf/thingsboard.yml /etc/thingsboard/conf/thingsboard.yml.bak2.4.1
* Upgrade instruction: https://thingsboard.io/docs/user-guide/install/upgrade-instructions/#ubuntucentos-18

Notes:
* MUST backup current sudo cp /etc/thingsboard/conf/thingsboard.yml
* wget https://github.com/thingsboard/thingsboard/releases/download/v2.4.3/thingsboard-2.4.3.deb
* `sudo dpkg -i thingsboard-2.4.3.deb `=> To choose new configuration file (Y or I)
* TO CHANGE NEW **/etc/thingsboard/conf/thingsboard.yml** WITH DATABASE TYPES AND DATABASE PASSWORD
` ts:`
    `type: "${DATABASE_TS_TYPE:cassandra}"`
* `sudo /usr/share/thingsboard/bin/install/upgrade.sh --fromVersion=2.4.2`
* sudo service thingsboard start

Execute script to migrate latest timeseries data from Cassandra to PostgreSQL
* sudo /usr/share/thingsboard/bin/install/upgrade.sh --fromVersion=3.0.1-cassandra
