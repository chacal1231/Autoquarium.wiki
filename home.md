# **Comunicaciones-Autoquarium**
El módulo de comunicaciones tiene como objetivo implementar un sistema de comunicación utilizando un módulo WiFi-Serial (ESP8266) el cual será utilizado para enviar y recibir información a la página web del proyecto. La página web está programada en PHP, estará alojada en un hosting donde el usuario podrá acceder remotamente. Se enviarán notificaciones vía SMS y correo electrónico usando API's.

# **Equipo de desarrollo**
El equipo de desarrollo del módulo de comunicaciones está conformado por las siguientes personas.

Jesus David Macmahon Vergara (jedmacmahonve@unal.edu.co) -> PHP, LM32 y diseño 3D

Anderson Danilo Guerrero Calpa (adguerreroc@unal.edu.co) -> LM32 y Verilog

Oscar Leonel Sanchez Conde (olsanchezco@unal.edu.co) -> LM32 y Verilog

# **Funcionamiento**

Este módulo se encarga de realizar la comunicación entre la página web y los diferentes periféricos que controlan las variables de estado en la pecera. Estos periféricos entregan la información al módulo de comunicación y este se encarga de enviarlos utilizando Wi-Fi al hosting.

![](http://i.imgur.com/2V4VePi.png)

# **Página web**
La página web fue desarrollada en PHP (bootstrap), esta utiliza como gestor de base de datos MySql con el fin de almacenar y mostrar los datos. La comunicación del módulo Wi-Fi (ESP8266) y la página web está basada en sockets.

![](http://i.imgur.com/5qLl4h2.png)

### **Página web en funcionamiento**
![](http://i.imgur.com/WuxZhMz.png)

### **Input/Output**
![](http://i.imgur.com/z1U0IKc.png)

### **Módulo de comunicaciones**
![](http://i.imgur.com/sfr94Ch.png)
### **Diagrama de flujo**
![](http://i.imgur.com/ZwaSsgt.png)