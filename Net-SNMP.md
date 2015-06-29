Текущая версия: [**5.7.3-2**](http://zyyy.ru/DNS-327L%20net-snmp%20Package%20v5.7.3-2_06292015)

Community: **dlink**

Конфиг: **/mnt/HD/HD_a2/Nas_Prog/net-snmp/etc/snmpd.conf**

_Добавленные OIDs с параметрами исполнения скриптов:_
* .1.3.6.1.3.35514.2.1 /usr/sbin/temperature_monitor -c 0 -- температура HDD1 по данным монитора температуры
* .1.3.6.1.3.35515.2.1 /usr/sbin/temperature_monitor -c 1 -- температура HDD2 по данным монитора температуры
* .1.3.6.1.3.35516.2.1 /usr/sbin/temperature_monitor -b -- температура CPU по данным монитора температуры
* .1.3.6.1.3.35517.2.1 /usr/sbin/fan_control -g 0 -- температура HDD1, HDD2 и CPU по данным фан-контроля
* .1.3.6.1.3.35518.2.1 /mnt/HD/HD_a2/Nas_Prog/net-snmp/bin/fan_state -- состояние вентлятора(ON - вкл, OFF - выкл)

Более подробную информацию можно найти на http://www.net-snmp.org/wiki/

***
