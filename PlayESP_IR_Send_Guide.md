简要说明红外发送设置
***
## 红外模块调试参考
    红外发射器大多是使用Ga、As等材料制成的红外发射二极管，能够通过的电流越大，发射角度越小，产生的发生强度越大，传输的距离就越远，传输距离正比于发射强度的平方根，通常发射电流在100mA，使用脉冲发射的方式。

## 红外与ESP8266连接关系

红外接收		TSOP4838			GPIO12
红外发送		TSAL6200			GPIO14

## 红外发送设置	
使用GPIO14
![](https://vgy.me/yjv7Ga.png)

## 红外接收设置	
### 使用TSOP4838
使用GPIO12，目前这一功能似乎无太大用处，读到的仅仅是RAW值
![](https://vgy.me/YVl0UX.png)

## 使用IR-TXRX
### 接收
可以接收红外发送设备的发送值，在设备中查看接收的数值后，可以利用此数值来定义操作，比如
 IF value=12345678 then  
    <action for this value>
 ENDIF

### 发送
需要使用http命令来操作红外发送


http命令发送格式为

http://<ip-addr. of your device>/
control?cmd=IRSEND,<Encoding>,<Value>,<Bitlength>

举例

http://<ip-addr>/control?cmd=IRSEND,NEC,0FB123C7,32
以NEC的编码方式发送32bit数值0FB123C7
编码格式支持NEC, JVC, RC5,RC6，SAMSUNG,SONY,PANASONIC