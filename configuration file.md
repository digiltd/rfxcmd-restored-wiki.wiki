# Configuration file

The main configuration file for RFXcmd is the config.xml. The file can have different names, but the config.xml is the default that will be loaded if not anything else is specified.

When a change of settings is made in the config.xml, the RFXcmd as to be restarted, as it only read the config.xml during startup. The RFXcmd will only read config file during startup.

It is possible to keep different config files for different configurations and then load the specific config file when some features is wanted.

#### Version

_<version>_

The version tag is not currently in use. The value should be 1.

### Serial device

Serial configuration, the rate is default suited for RFXtrx433, as well the timeout. If the serial device is not defined here, it must be defined on the command line. The command line serial device will hold higher priority when device is chosen.

_<serial_device>_

Serial device of the connected RFXtrx433 device, example on Raspberry Pi this would most likely be /dev/ttyUSB0 and on OSX it could be /dev/tty.usbserial-03VHG0NE.

_<serial_rate>_

The default serial rate for RFXtrx433 is 38400, and should not be changed.

_<serial_timeout>_

The serial timeout in seconds, 9 seconds is default.

### Process

_<process_rfxmsg>_

If the user wants to run RFXcmd without collecting data from RFX device, and only keep it listening via the socket, then this should be set as yes.

### Daemon

_<daemon_active>_

Default: No

Run the RFXcmd as a daemon service (works only under unix flavors)

_<daemon_pidfile>_

If the pidfile is not defined it will be saved in the same path as the RFXcmd.

### Trigger

_<trigger_active>, <trigger_onematch>, <trigger_file>, <trigger_timeout>_

See more on trigger settings on the [Trigger page](https://web.archive.org/web/20160329153808/http://rfxcmd.eu/?page_id=187).

### MySQL

_<mysql_active>, <mysql_server>, <mysql_database>, <mysql_username>, <mysql_password>_

See more on mysql settings on the [MySQL page](https://web.archive.org/web/20160329153808/http://rfxcmd.eu/?page_id=131).

### SqLite

_<sqlite_active>, <sqlite_database>, <sqlite_table>_

More help to be written.

### PgSql

_<pgsql_active>, <pgsql_server>, <pgsql_database>, <pgsql_port>, <pgsql_username>, <pgsql_password>, <pgsql_table>_

See more on pgsql settings on the [PgSql page](https://web.archive.org/web/20160329153808/http://rfxcmd.eu/?page_id=141).

### Logging

_<loglevel>_

At the moment only info, error, debug can be used. This is at the moment only used in development and info will not output any information at all. debug will be very detailed. The logevents from error and debug will be logged in rfxcmd.log file.

_<logfile>_

Possibility to add the path and logfile name where the log will be written. Default is to write to same directory as RFXcmd and use the filename rfxcmd.log.

### Graphite

Graphite is an data process server, maybe more advanced version as RRD with graphical GUI etc. Please see more information about graphite here: [http://graphite.readthedocs.org](https://web.archive.org/web/20160329153808/http://graphite.readthedocs.org)

<graphite_active>

Default: No, set to Yes to activate

<graphite_server>

The server name/ip address of the Graphite server

<graphite_port>

The server address and port for the graphite server.

### xPL

XPL is a protocol designed for home automation, and lot of home automation software uses xPL protocol, this will allow RFXcmd to send sensor data to xPL server. Note, that not all sensors have yet been configured with xPL. 

Please see more at [http://xplproject.org.uk](https://web.archive.org/web/20160329153808/http://xplproject.org.uk)

<xpl_active>

Default: No, set to Yes to activate

<xpl_host>

The host settings to send the incoming data in xPL format.

### Socket server

<socketserver>, <sockethost>, <socketport>

Configuration for the incoming socket communication, the RFXcmd will open a listening socket to receive RFX commands (raw) and will forward them to the RFX device. More information on the [Socket Server page](https://web.archive.org/web/20160329153808/http://rfxcmd.eu/?page_id=173).

### Whitelist

If the whitelist is active, it will only parse the incoming data that match the regex inside the whitelist file.

_<whitelist_active>_

Default: No, set to Yes to activate

_<whitelist_file>_

The filename of the whitelist file.

#### WeeWx

_<weewx_active>_

To make it possible to export data to [WeeWx](https://web.archive.org/web/20160329153808/https://code.google.com/p/rfxcmd/wiki/WeeWx). Set to yes for activate the function, default no.

###  RRD export

_<rrd_active>, <rrd_path>_

User provided function to export sensor data to RRD, still experimental as there are only two sensors that support this 0x52 and 0x5A. Basically the trigger function could be used for RRD export as well. Not decided if this function will be extended or not.

### Barometric adjustment

If there is a need to adjust the barometric value of the sensor 0x54, then it can be made with this parameter.

_<barometric>_

Default: 0

### Message log

This will log all incoming and outgoing RFX messages in a specified file. The function has been created to be able to send traffic logs for troubleshooting or testing.

_<log_msg>_

Default: no

Wen set to yes the log will use the log file specified in the log_msgfile tag.

_<log_msgfile>_

Default: msg.log

Set the filename, or the complete path and filename. Default path is the same as the RFXcmd.

#### Protocol Configuration

_<protocol_startup>, <protocol_file>_

The RFXcmd can activate/deactivate protocol configuration of the RFXtrx433 during startup, from an special protocol configuration file.

### Default config.xml file
    
    <config>
            <version>1</version>
            
            <!-- Serial -->
            <serial_device>/dev/ttyUSB0</serial_device>
            <serial_rate>38400</serial_rate>
            <serial_timeout>9</serial_timeout>
    
            <!-- Process -->
            <process_rfxmsg>no</process_rfxmsg>
    
            <!-- Daemon -->
            <daemon_active>no</daemon_active>
            <daemon_pidfile>/var/run/rfxcmd.pid</daemon_pidfile>
            
            <!-- MySQL -->
            <mysql_active>no</mysql_active>
            <mysql_server>localhost</mysql_server>
            <mysql_database>rfxcmd</mysql_database>
            <mysql_username>user</mysql_username>
            <mysql_password>password</mysql_password>
            
            <!-- Trigger -->
            <trigger_active>no</trigger_active>
            <trigger_onematch>no</trigger_onematch>
            <trigger_file>trigger.xml</trigger_file>
            <trigger_timeout>10</trigger_timeout>
            
            <!-- Sqlite -->
            <sqlite_active>no</sqlite_active>
            <sqlite_database>sqlite.db</sqlite_database>
            <sqlite_table>rfxcmd</sqlite_table>
            
            <!-- PgSQL -->
            <pgsql_active>no</pgsql_active>
            <pgsql_server>localhost</pgsql_server>
            <pgsql_database>rfx</pgsql_database>
            <pgsql_port>5432</pgsql_port>
            <pgsql_username>rfxuser</pgsql_username>
            <pgsql_password>rfxuser1</pgsql_password>
            <pgsql_table>rfxcmd</pgsql_table> 
    
            <!-- Logging -->
            <loglevel>error</loglevel>
            <logfile>rfxcmd.log</logfile>
            
            <!-- Graphite -->
            <graphite_active>no</graphite_active>
            <graphite_server>127.0.0.1</graphite_server>
            <graphite_port>2003</graphite_port>
            
            <!-- xPL -->
            <xpl_active>no</xpl_active>
            <xpl_host>127.0.0.1</xpl_host>
            
            <!-- Socket server -->
            <socketserver>yes</socketserver>
            <sockethost>localhost</sockethost>
            <socketport>55000</socketport>
            
            <!-- Whitelist -->
            <whitelist_active>no</whitelist_active>
            <whitelist_file>whitelist.xml</whitelist_file>
            
            <!-- Weewx -->
            <weewx_active>no</weewx_active>          
            
            <!-- RRD -->
            <rrd_active>no</rrd_active>
            <rrd_path></rrd_path>
            
            <!-- Barometric adjustemnt, only 0x54 -->
            <barometric>0</barometric>
            
            <!-- Log messages -->
            <log_msg>no</log_msg>
            <log_msgfile>msg.log</log_msgfile></config>
    
            <!-- Protocol configuration -->
            <protocol_startup>no</protocol_startup>
            <protocol_file>protocol.xml</protocol_file>
    
    </config>
    
    
