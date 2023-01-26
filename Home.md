## **What is i2c protocol.**    

I2c (Inter-Integrated Circuit) protocol is a serial communication protocol and is normally used for short distance communication means communication within same circuit board. It's a simple bus having 2 wires for data communication between master and slaves they are SDA and SCL. SDA is data signal line (Serial data), SCL is clock signal line(Serial clock used for all data communication).   
I2c supports multi-master and multi-slaves, so many masters can use the bus at a given time with some priority(arbitration). It is a half duplex protocol (either master or slave can send data at a time through SDA line). Either write or read operation can be performed via bus at a time.
 
## **Start and stop conditions in i2c.**   
I2c has extra start and stop bits called overhead bits. By default SDA and SCL lines have high impedance (because of the presence of pull up resistor on the bus, the bus lines are driven to logic high) hence by default, the bus lines will be in logic high condition (1). Whenever the SDA line is logic 0 and SCL line is logic 1, the masters can recognize the start condition and hence drives the data over the bus. After the successful transmission of data over the bus, SDA line is driven to logic high (1) and SCL will be in the same logic 1 state, this indicates the stop condition in i2c.    
**START CONDITION :** SDA = logic 0;  SCL = logic 1;       
**STOP CONDITION :** SDA = logic 1;   SCL = logic 1;       

      
  


