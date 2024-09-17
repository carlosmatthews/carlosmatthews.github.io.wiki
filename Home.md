[https://www.zabbix.com/download?zabbix=7.0&os_distribution=ubuntu&os_version=22.04&components=server_frontend_agent&db=pgsql&ws=apache](https://www.zabbix.com/download?zabbix=7.0&os_distribution=ubuntu&os_version=22.04&components=server_frontend_agent&db=pgsql&ws=apache)

Luego de instalar zabbix modificar el archivo  /etc/zabbix/zabbix_server.conf

CacheSize=2G


HistoryCacheSize=512M


HistoryIndexCacheSize=400M