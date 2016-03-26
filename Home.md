Welcome to the conf wiki!

shadowsocks-server:

`cat /etc/shadowsocks-server.json`

    {
       "server":"your-server-ip",
       "local_port":1080,
       "port_password":
        {
	    "port_number1":"passwd1",
	    "port_number2":"passwd2",
	    "port_number3":"passwd3",
	    ...
	    "port_numbern":"passwdn"
        },
        "timeout":300,
        "method":"aes-256-cfb"
     }


`cat /etc/shadowsocks-client.json`

    {
    "server":"server_ip_address",
    "server_port":your-port-number,
    "local_address": "127.0.0.1", # bind address:127.0.0.0  0.0.0.0
    "local_port":1080,
    "password":"your-password",
    "timeout":300,
    "method":"aes-256-cfb",
    "fast_open": false,
    "workers": 2
    }