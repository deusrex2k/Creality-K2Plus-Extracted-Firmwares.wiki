### Known web interfaces
* Fluid: http://printerip:4408
* Camera: http://printerip:8000
* Websocket: http://printerip:9999
* Web server: http://printerip

### Websocket
The printer communicates with Creality Print over port 9999. This is used to send data like current nozzle position, current file printing, and materials loaded. Basically, you can use this to get all the information you can see when you view your Device in Creality Print. You can also send some data to the printer, such as update the color of any non-RFID filament loaded. 

You can use Wireshark to monitor the traffic between Creality Print on your computer to the printer to see what capabilities it has. For example, you can see that when you update the filament color in Creality Print, this command is sent over the Websocket connection:

`{"method":"set","params":{"modifyMaterial":{"id":0,"boxId":0,"rfid":"","type":"PLA","vendor":"Creality","name":"Ender-PLA","color":"#06c84ff","minTemp":190.0,"maxTemp":240.0,"pressure":0.04}}}`

This command will return the materials currently loaded into the CFS:

`{"method":"get","params":{"boxsInfo":1,"boxConfig":{}}}`

### Webserver
The printer has a basic webserver that it uses to supply some images and json files to Creality Print that wouldn't make sense to send over the Websocket connection. 