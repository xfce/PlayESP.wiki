2.5.红外模块调试参考
红外发射器大多是使用Ga、As等材料制成的红外发射二极管，能够通过的电流越大，发射角度越小，产生的发生强度越大，传输的距离就越远，传输距离正比于发射强度的平方根，通常发射电流在100mA，使用脉冲发射的方式。
2.5.1.红外与ESP8266连接关系
红外接收		TSOP4838			GPIO12
红外发送		TSAL6200			GPIO14
2.5.2.红外发送设置	
使用GPIO14


2.5.3.红外接收设置	
2.5.3.1.使用TSOP4838
使用GPIO12，目前这一功能似乎无太大用处，读到的仅仅是RAW值

2.5.3.2.使用IRrecDumpV2
使用IRrecDumpV2，串口会有许多输出。只需要最上面输出的3个值
1.协议，2.十六进制编码，3.编码长度
IRrecDumpV2的输出

 
2.5.3.3.IRrecDumpV2的使用
不用使用ESP8266的RX管脚控制红外发送和接受，
否则，需要在setup()函数中增加
Serial.begin(115200,SERIAL_8N1,SERIAL_TX_ONLY)，并且ESP8266的串口功能会收到限制
2.5.4.使用IR-TXRX
2.5.4.1.接收
可以接收红外发送设备的发送值，在设备中查看接收的数值后，可以利用此数值来定义操作，比如
 IF value=12345678 then  
    <action for this value>
 ENDIF

2.5.4.2.发送
需要使用http命令来操作红外发送	。
最简单的方式，是先使用arduino 的IRrecvDumpV2.ino配合TSOP4838来解码，获得需要发送的值。
http命令发送格式为
http://<ip-addr. of your device>/
control?cmd=IRSEND,<Encoding>,<Value>,<Bitlength>
举例
http://<ip-addr>/control?cmd=IRSEND,NEC,0FB123C7,32
以NEC的编码方式发送32bit数值0FB123C7
编码格式支持NEC, JVC, RC5,RC6，SAMSUNG,SONY,PANASONIC