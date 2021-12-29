Welcome to the JaaduVision wiki!

Many of the open source performance monitoring tools run an agent on host being monitored. Installation of an agent may require additional firewall path to be opened from web server; where performance monitoring server functionality runs, to the monitored host, and a agent listen port to be opened up in iptable on monitored host. JaaduVision is agentless solution, it can re-use any firewall path opened from host being monitored to central proxy server that can either store data locally or proxy to other server that is used as performance monitoring server. 

Architecture
![](https://github.com/venkatbhat62/JaaduVision/blob/main/JaaduVision%20Architecture%20With%20Proxy%20Server.jpg)

![](https://github.com/venkatbhat62/JaaduVision/blob/main/JaaduVision%20Architecture%20No%20Proxy%20Server.jpg)