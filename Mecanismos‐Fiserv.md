# Tabla de Contenido

## Especificacion Tecnica Servicio: SrvCreditCardBillCycleUPDService - CreditCardBillCycleUPD

## Informacion Mensajeria
| No. | Nombre Servicio | Descripcion Interfaz | Canal | Proveedor | Nombre Operacion | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvCreditCardBillCycleUPD | API para actualizar el ciclo de facturación | PB BM | Fiserv | CreditCardBillCycleUPD | prodschnsmngt |


## Informacion del Legado

| Servicio | M.CMS.BILLING.CYCLE.UPD   |
| -------------------------- | -------------------------- |
| Operacion | R8V1  |
| Entidad | Fiserv |
| Plataforma | IIB |
| Protocolo | MQ |
| Formato | XML |
| Modelo Consumo | Asincrono |

## Contexto de exposicion Backend

| Contexto                | N/A |
| ----------------------- | ------------------------------------------- |
| Seguridad               | N/A |
| Nombre MPG/WSP          | N/A |
|  Internal/External      | N/A |
| Contrato (WSDL/Swagger) | N/A |

## Mapeos

## Mensaje Solicitud

<table border='1' cellspacing='0' cellpadding='5'>
<thead>
<tr><th colspan='14'>Mensaje Solicitud</th></tr>
<tr><th colspan='4'>Campo Origen<br>ESB</th><th colspan='9'>Campo Destino<br>Backend</th></tr>
<tr><th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Formato</th><th>Procedimiento</th><th>Descripcion</th><th>Metodo de Ofuscamiento</th><th>Ejemplo</th></tr>
</thead>
<tbody>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_HEADER.MSGID</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>MsgID del arbol MQMD de la transaccion MQ (UDP_MSGID)</td>
	<td>N/A</td>
	<td>M.CMS.BILLING.CYCLE.UPD</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_HEADER.VERSION</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Version del servicio (VERSION)</td>
	<td>N/A</td>
	<td>R8V1</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_HEADER.CLIENTID</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>"Organización('ORG)"</td>
	<td>N/A</td>
	<td>"802"</td>
</tr>
<tr>
	<td>CreditCardBillCycleUPDRequest.CreditCardBillCycleUPDRq.RqUID</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_HEADER.CORRELID</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>Numero identificador de la transaccion. </td>
	<td>N/A</td>
	<td>1697842375843</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_HEADER.CONTEXT</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Inicio de sesion del usuario en el sistema de seguridad (CONTEXT)</td>
	<td>N/A</td>
	<td>00000V000VMF</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_HEADER.NAME</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Nombre de usuario en el inicio de sesion (NAME)</td>
	<td>N/A</td>
	<td>"00000V000VMF"</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_MSGIN.ORG</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Inicio de sesion del usuario en el sistema de seguridad (CONTEXT)</td>
	<td>N/A</td>
	<td>00000V000VMF</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_MSGIN.NAME </td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Nombre de usuario en el inicio de sesion (NAME)</td>
	<td>N/A</td>
	<td>"00000V000VMF"</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_MSGIN.ORG</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Codigo de la organización (ORG)</td>
	<td>N/A</td>
	<td>802</td>
</tr>
<tr>
	<td>CreditCardBillCycleUPDRequest.CreditCardBillCycleUPDRq.DataRq.AccountNumber</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_MSGIN.ACCT_NBR</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>Número de tarjeta</td>
	<td>creditCard</td>
	<td>0004357299984668789</td>
</tr>
<tr>
	<td>CreditCardBillCycleUPDRequest.CreditCardBillCycleUPDRq.DataRq.BillingCycle</td>
	<td>Int</td>
	<td>1</td>
	<td>N/A</td>
	<td>VMX_ROOT.VMX_MSGIN.BILL_CYC</td>
	<td>Int</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>Ciclo facturación</td>
	<td>N/A</td>
	<td>15</td>
</tr>
</tbody>
</table> 

## Mensaje Respuesta
### Mensaje Respuesta Exitosa

<table border='1' cellspacing='0' cellpadding='5'>
<thead>
<tr><th colspan='14'>Mensaje Respuesta Exitoso </th></tr>
<tr><th colspan='4'>Campo Destino<br>Backend</th><th colspan='9'>Campo Origen<br>ESB</th></tr>
<tr><th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Formato</th><th>Procedimiento</th><th>Descripcion</th><th>Metodo de Ofuscamiento</th><th>Ejemplo</th></tr>
</thead>
<tbody>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/Status/StatusCode</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Homologación</td>
	<td>Codigo del estado de la transaccion homologado del bus</td>
	<td>N/A</td>
	<td>0</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/Status/Severity</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Homologación</td>
	<td>"Escalafon del error asociado al estado de la transaccion donde : - Info : mensaje informativo de la transaccion"</td>
	<td>N/A</td>
	<td>Info</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/Status/StatusDesc</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Homologación</td>
	<td>Descripcion del estado de la transaccion homologado del bus</td>
	<td>N/A</td>
	<td>Transacción Exitosa</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/Status/AdditionalStatus/StatusCode</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Constante</td>
	<td>Codigo del estado de la transaccion del backend (UDP_CODRESP)</td>
	<td>N/A</td>
	<td>0000'</td>
</tr>
<tr>
	<td>VMX_ROOT/VMX_MSGOUT/RC_DATA/RETURN_DESC</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/Status/AdditionalStatus/StatusDesc</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>Descripcion del estado de la transaccion del backend</td>
	<td>N/A</td>
	<td>Transacción Exitosa</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/RqUID</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Numero identificador de la transaccion Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>1719435709207</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/ApprovalId</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Numero identificador de la transaccion Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>1719435709207</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientApp/Org</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Número de organización  Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>802</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientApp/Name</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Nombre del Cliente. Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>ADL</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientApp/Version</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Versión del aplicativo. Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>1</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/Channel</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Nombre del canal o aplicación consumidora Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>PB</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/BankInfo/BankId</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Código del banco. Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>0002</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientDt</td>
	<td>Datetime</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>timestamp </td>
	<td>Mapeo</td>
	<td>"Fecha en que se realiza la transacción Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>timestamp </td>
	<td>2022-11-30T13:36:21.913</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/IPAddr</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"IP de donde se consume el servicio Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>186.84.91.45</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/SessKey</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Identificación de la sesión del cliente Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>ctDrWnBzz1t2FBrpR8xsd6MmnndjrJYT1p3Qw4Vl68Qg3jXjvhyJ</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/UserId/CustLoginId</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Id del login del cliente Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>BPFirstdata</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/UserId/GovIssueIdent/GovIssueIdentType</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Tipo de identificación del usuario Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>NIT</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/UserId/GovIssueIdent/IdentSerialNum</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Número de identificación del usuario Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>CANALES</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/KeyAcctId</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Id de cuenta clave Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>tt</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/Reverse</td>
	<td>Boolean</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Indicador de Reverso de la transacción  Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>false</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/Language</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Lenguaje Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>es_CO</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/NextDay</td>
	<td>Datetime</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>timestamp </td>
	<td>Mapeo</td>
	<td>"Fecha del día siguiente Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>timestamp </td>
	<td>2022-11-30T13:36:21.913</td>
</tr>
</tbody>
</table>

### Mensaje Respuesta Error

<table border='1' cellspacing='0' cellpadding='5'>
<thead>
<tr><th colspan='14'> Mensaje Respuesta Error</th></tr>
<tr><th colspan='4'>Campo Destino<br>Backend</th><th colspan='9'>Campo Origen<br>ESB</th></tr>
<tr><th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Formato</th><th>Procedimiento</th><th>Descripción</th><th>Método de Ofuscamiento</th><th>Ejemplo</th></tr>
</thead>
<tbody>
<tr>
	<td>VMX_ROOT.VMX_MSGOUT.RC_DATA.RETURN_CODE</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs.Status.StatusCode                                          </td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Homologación</td>
	<td>Codigo del estado de la transaccion homologado del bus</td>
	<td>N/A</td>
	<td>100</td>
</tr>
<tr>
	<td>VMX_ROOT.VMX_MSGOUT.RC_DATA.RETURN_CODE</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs .Status.Severity</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Homologación</td>
	<td>"Escalafon del error asociado al estado de la transaccion donde : - Error : Error de aplicación, de negocio o de conectividad"</td>
	<td>N/A</td>
	<td>Error</td>
</tr>
<tr>
	<td>VMX_ROOT.VMX_MSGOUT.RC_DATA.RETURN_CODE</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs.Status.StatusDesc                                         </td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Homologación</td>
	<td>Descripcion del estado de la transaccion homologado del bus</td>
	<td>N/A</td>
	<td>No es posible procesar la transacción. Comuníquese con la Entidad.</td>
</tr>
<tr>
	<td>VMX_ROOT.VMX_MSGOUT.RC_DATA.RETURN_CODE</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs.Status.AdditionalStatus.StatusCode</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>Codigo del estado de la transaccion del backend </td>
	<td>N/A</td>
	<td>VPL5SCE07E</td>
</tr>
<tr>
	<td>VMX_ROOT.VMX_MSGOUT.RC_DATA.RETURN_DESC</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs.Status.AdditionalStatus.StatusDesc</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>Descripcion del estado de la transaccion del backend</td>
	<td>N/A</td>
	<td>NO VALID CARDS ARE ASSOCIATED WITH THIS CUSTOMER</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/RqUID</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Numero identificador de la transaccion Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>1719435862409</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/ApprovalId</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Numero identificador de la transaccion Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>1719435862409</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientApp/Org</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Número de organización  Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>802</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientApp/Name</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Nombre del Cliente. Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>ADL</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientApp/Version</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Versión del aplicativo. Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>1</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/Channel</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Nombre del canal o aplicación consumidora Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>PB</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/BankInfo/BankId  </td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Código del banco. Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>0002</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/ClientDt</td>
	<td>Datetime</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>timestamp </td>
	<td>Mapeo</td>
	<td>"Fecha en que se realiza la transacción Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>timestamp </td>
	<td>2022-11-30T13:36:21.913</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/IPAddr </td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"IP de donde se consume el servicio Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>186.84.91.45</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/SessKey</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Identificación de la sesión del cliente Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>ctDrWnBzz1t2FBrpR8xsd6MmnndjrJYT1p3Qw4Vl68Qg3jXjvhyJ</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/UserId/CustLoginId</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Id del login del cliente Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>BPFirstdata</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/UserId/GovIssueIdent/GovIssueIdentType</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Tipo de identificación del usuario Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>NIT</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/UserId/GovIssueIdent/IdentSerialNum</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Número de identificación del usuario Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>CANALES</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/KeyAcctId</td>
	<td>String</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Id de cuenta clave Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>tt</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/Reverse</td>
	<td>Boolean</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Indicador de Reverso de la transacción  Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>false</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/Language</td>
	<td>String</td>
	<td>1</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>Mapeo</td>
	<td>"Lenguaje Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>N/A</td>
	<td>es_CO</td>
</tr>
<tr>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>N/A</td>
	<td>CreditCardBillCycleUPDResponse/CreditCardBillCycleUPDRs/MsgRqHdr/NextDay</td>
	<td>Datetime</td>
	<td>0..1</td>
	<td>N/A</td>
	<td>timestamp </td>
	<td>Mapeo</td>
	<td>"Fecha del día siguiente Datos del request almacenados en  variablres de metodos de recuperacion."</td>
	<td>timestamp </td>
	<td>2022-11-30T13:36:21.913</td>
</tr>
</tbody>
</table>

## Homologaciones

| Nombre de la BD:          | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: | ESB_DATAIL_ERROR y ESB_ERROR |
| Si se guarda en cache indicar su nombre: | 	ERRORS |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar: | RETURN_CODE |