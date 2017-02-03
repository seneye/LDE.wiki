#The Local Data Exchange
Seneye devices are able to transmit data to a 3rd party URL using a feature built into the SWS and SCA.

A HTTP POST request is issued by SCA or SWS to a single URL. The content of the request is digitally signed and contain the result of the measurements and the warning state. The latest reading from the device will be posted. This allows you to log data locally and/or remotely to your own server.



