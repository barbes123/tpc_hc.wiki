Connecting:

      telnet 172.18.4.215 1470

Open GUI:

      caen

Go to Module Display "d" and set up the parameters; use "p" to navigate to advanced parameters

Disable line mode:
  
      press CTRL + ]

      mode char

Start Grafana script

      python3 terminal_module_interrogator.py

Grafana: 

      http://172.18.4.104:3010/