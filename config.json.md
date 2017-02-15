# config.json
The config.json file stores all of the necessary information that the Ranking Bot needs in order to function. It is advised to copy the config.example.json file that is supplied in the releases and then tweak it according to your needs.

## config.example.json
    {
      "database": {
        "type": "mysql",
        "server": "127.0.0.1",
        "username": "YourDBUser",
        "password": "YourDBPassword",
        "dbname": "YourDBName",
        "prefix": "rnk_"
      },
      "teamspeak": {
        "sq_ip": "ts.example.com",
        "sq_port": 10011,
        "username": "YourSQUser",
        "password": "YourSQPassword",
        "ts_port": 9987
      },
      "ranking": {
        "max_idle_time": 15,
        "ranks": []
      },
      "clients": {
        "member_group": null
      }
    }

## Variables
### database
This object stores all of the database configuration.
#### type
Defines the type of database you want to connect to. Currently `mysql` is the only supported value.
#### server
Hostname or IP address of the database server (Linux builds require IP address).
#### username
Username to authenticate to the database server with.
#### password
Password to authenticate to the database server with.
#### dbname
Name of the database to use.
#### prefix
An optional table prefix to use.

***

### teamspeak
This object stores all of the TeamSpeak configuration.
#### sq_ip
Hostname or IP address of the TeamSpeak server (Linux builds require IP address).
#### sq_port
ServerQuery port to connect to.
#### username
ServerQuery username to authenticate with.
#### password
ServerQuery password to authenticate with.
#### ts_port
Port of the TeamSpeak server to connect to.

***

### ranking
This object stores configuration for the ranking system.
#### max_idle_time
Maximum amount of time a client can be idle before they stop accumulating time.
#### ranks
Array of ServerGroup IDs in the order they should be assigned, e.g. `[ 1000, 1001, 1002, 1003, 2060, 2071 ]`.

***

### clients
This object stores configuration for clients.
#### member_group
Optional ServerGroup ID to add users to when they are first registered in the system.