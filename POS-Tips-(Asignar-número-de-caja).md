## Relación entre IP's y el número de caja para el servidor
Esto es muy importante por que aunque tengas las cajas con un número configurada, todo trabaja segun el archivo **host** de Windows.
> 172.16.34.47	CAJA3  
> 172.16.34.6	CAJA2  
> 172.16.34.6	CAJA02-T3215  
> 172.16.34.46	CAJA1  
> 172.16.34.46	caja01-t3215

## Link Server de cajas en el servidor
Ya que se tienen las cajas en configuradas en el servidor, también se deben de configurar en el servidor los linked server a dichas cajas.

![](https://cgi.melody-milano.com.mx/github/LinkedServer.PNG)

### Cambiar número de caja en en base de datos
> Información de la tienda pos.cnfConfiguracionSucursalLocalCnf  
> Información de la caja pos.cnfConfiguracionCajaLocalCnf  
> UPDATE pos.cnfConfiguracionCajaLocalCnf set codigoCaja = 2  
> UPDATE pos.trxTransaccionesCab SET codigoCaja = 2  
> UPDATE  pos.venControlCajareg SET codigoCaja = 2  