# Tabla de Contenido

## Especificacion Tecnica Servicio: SrvEndorsementCustomerDepositFlexcube - EndorsementCustomerDeposit

## Informacion Mensajeria
| No. | Nombre Servicio | Descripcion Interfaz | Canal | Proveedor | Nombre Operacion | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvCustomerDepositAdmin_EndorsementCustomerDeposit | Endoso de CDT desde el aplicativo de SOFIA hasta FC | Sofia | Flexcube | EndorsementCustomerDeposit | accounts |


## Informacion del Legado

| Servicio | FCUBSTDService |
| :- | :- |
| Operacion | ModifyTDAcc |
| Entidad | Flexcube |
| Plataforma | IIB |
| Protocolo | JMS |
| Formato | XML |
| Modelo Consumo | Asincrono |

## Contexto de exposicion Backend
| Contexto                | N/A  |
| :- | :- |
| Seguridad               | N/A  |
| Nombre MPG/WSP          | N/A  |
|  Internal/External      | N/A  |
| Contrato (WSDL/Swagger) | N/A  |

## Mapeos

## Mensaje Solicitud
| |
| --- |
| NameSpaces: <br>v1 = "urn://grupoaval.com/accounts/v1/"<br>ifx = "urn://grupoaval.com/xsd/ifx/"<br>v2 = "urn://grupoaval.com/xsd/ifx/v2/" |
|  |

<table border='1' cellspacing='0' cellpadding='5'>
<thead>
<tr><th colspan='14'>Mensaje Solicitud</th></tr>
<tr>
  <th colspan='4'>Campo Origen<br>ESB</th>
  <th colspan='9'>Campo Destino<br>Flexcube</th>
</tr>
<tr>
  <th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th>
  <th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Formato</th><th>Procedimiento</th><th>Descripcion</th><th>Metodo de Ofuscamiento</th><th>Ejemplo</th>
</tr>
</thead>
<tbody>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:RqUID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/MSGID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador unico del mensaje que entrega la aplicacion.</td>
      <td></td>
      <td>XZ0002145590</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Channel</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Codigo del canal. Se debe realizar homologacion</td>
      <td></td>
      <td>EXTSYS</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>CUTOFFSTAT</td>
      <td></td>
      <td>CUTOFFSTAT</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/VALUE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Señal que indica la jornada. Jornada normal = 1. Jornada adicional = 2</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>SSUPERVISION</td>
      <td></td>
      <td>SSUPERVISION</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:KeyAcctId</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/VALUE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Valor señal de supervision. Puede tomar los valores SI(1) o NO(2)</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/BRANCH</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo de la Oficina.</td>
      <td></td>
      <td>112</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>TERMINAL</td>
      <td></td>
      <td>TERMINAL</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:IPAddr</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/VALUE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Direccion IP de donde se realiza la peticion</td>
      <td></td>
      <td>T93493/B</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE_USERID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificacion del usuario</td>
      <td></td>
      <td>PEDRO1</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/UBSCOMP</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>FCUBS</td>
      <td></td>
      <td>FCUBS</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SERVICE</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>FCUBSTDService</td>
      <td></td>
      <td>FCUBSTDService</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/OPERATION</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>ModifyTDAcc</td>
      <td></td>
      <td>ModifyTDAcc</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/SOURCE_OPERATION</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>ModifyTDAcc</td>
      <td></td>
      <td>ModifyTDAcc</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/USERID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>CHNLUSER1</td>
      <td></td>
      <td>CHNLUSER1</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>XREF</td>
      <td></td>
      <td>XREF</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:RqUID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/VALUE</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Identificador unico del mensaje que entrega la aplicacion</td>
      <td></td>
      <td>XZ0002145590</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>100</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor constante identificar tipo de identificacion</td>
      <td></td>
      <td>UIDNAME</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/VALUE</td>
      <td>String</td>
      <td>1..1</td>
      <td>100</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo Identificacion titular nuevo</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>100</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor constante identificar Numero de identificacion</td>
      <td></td>
      <td>UIDVAL</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_HEADER/ADDL/PARAM/VALUE</td>
      <td>String</td>
      <td>1..1</td>
      <td>100</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Valor de identificacion del Titular Nuevo</td>
      <td></td>
      <td>1001234567</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:AcctId</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/TERM_ACNO</td>
      <td>String</td>
      <td>0..1</td>
      <td>20</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de CDT</td>
      <td></td>
      <td>600000482840</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:Amt</td>
      <td>Decimal</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/TD_SALE_AMOUNT</td>
      <td>Decimal</td>
      <td>0..1</td>
      <td>100</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Valor de Venta de CDT</td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/AC_STAT</td>
      <td>String</td>
      <td>1..1</td>
      <td>1</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Estado de la cuenta. Siempre enviar A de activo.</td>
      <td></td>
      <td>A</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:JointholdersName[]/ifx:LegalName</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Jointholders[]/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>105</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre Titular Adicional<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>PEREZ</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:JointholdersUidName[]/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Jointholders[]/UIDNAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>3</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de identificacion de titular<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:JointholdersUidVal[]/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Jointholders[]/UIDVAL</td>
      <td>String</td>
      <td>1..1</td>
      <td>20</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de identificacion de titular<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>12345986</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:AcctIdFC</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Intdetails/BOOKACC</td>
      <td>String</td>
      <td>0..1</td>
      <td>12</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Cuenta abono rendimientos FC. Enviar nulo si no se va enviar cuenta abono rendimiento FC<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>500123456789</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:AcctIdSFB</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Tddetails/EXTSETTLEMENTACCOUNT</td>
      <td>String</td>
      <td>0..1</td>
      <td>14</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Enviar cuenta a cual acreditar intereses SFB. Solo enviar si es cuenta abono SFB<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>201234567890</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:OptDocType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/OPMODE</td>
      <td>String</td>
      <td>0..1</td>
      <td>1</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Modo de operacion del CDT<br>Posibles Valores<br>S- Solo Hay un titular (Si el valor externo es nulo enviar este valor)<br>J- En Conjunto (Usar si se necesitan todas las firmas)<br>E- Cualquiera titular (Usar si solo se necesita una firma autorizada)</td>
      <td></td>
      <td>S</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:OptDocType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/ACCTYPE</td>
      <td>String</td>
      <td>0..1</td>
      <td>1</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Cuenta tiene uno o mas titulares. SI opmode es es E o J enviar J. Si es S enviar S en este campo</td>
      <td></td>
      <td>S</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:Jointholders-Del-Name[]/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Jointholders-Del[]/NAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>105</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre Titular Adicional<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>PEDRO</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:Jointholders-Del-UidName[]/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Jointholders-Del[]/UIDNAME</td>
      <td>String</td>
      <td>1..1</td>
      <td>3</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de identificacion de titular<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/v1:Jointholders-Del-UidVal[]/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>FCUBS_REQ_ENV/FCUBS_BODY/Cust-Account-Full/Jointholders-Del[]/UIDVAL</td>
      <td>String</td>
      <td>1..1</td>
      <td>20</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de identificacion de titular<br>Si el campo viene nulo o vacio desde el canal No se debe enviar el TAG</td>
      <td></td>
      <td>1234567098</td>
    </tr>
  </tbody>
</table> 

## Mensaje Respuesta
### Mensaje Respuesta Exitosa
| |
| --- |
| NameSpaces: <br>v1 = "urn://grupoaval.com/accounts/v1/"<br>ifx = "urn://grupoaval.com/xsd/ifx/"<br>v2 = "urn://grupoaval.com/xsd/ifx/v2/" |
|  |

<table border='1' cellspacing='0' cellpadding='5'>
<thead>
<tr><th colspan='14'>Mensaje Respuesta Exitoso</th></tr>
<tr>
  <th colspan='4'>Campo Destino <br>Backend</th>
  <th colspan='9'>Campo Origen <br>ESB</th>
</tr>
<tr>
  <th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th>
  <th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Formato</th><th>Procedimiento</th><th>Descripcion</th><th>Metodo de Ofuscamiento</th><th>Ejemplo</th>
</tr>
</thead>
<tbody>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Codigo de Respuesta exitosa</td>
      <td></td>
      <td>0</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:Severity</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Codigo IFX</td>
      <td></td>
      <td>Info</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Estado de la transaccion</td>
      <td></td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/FCUBS_WARNING_RESP/WARNING[n]/WCODE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo_Respuesta_HOST<br>Se mapea unicamente la parte numerica del codigo de la respuesta</td>
      <td></td>
      <td>GW-SAV-03</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/FCUBS_WARNING_RESP/WARNING[]/WCODE<br>/FCUBS_BODY/FCUBS_WARNING_RESP/WARNING[]/WDESC</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje_Respuesta_HOST<br>Se concatenan el codigo y la descripcion entregados por FC separados por ?::?</td>
      <td></td>
      <td>GW-ROUT0003::No data found for the service, operation and source combination</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:RqUID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:RqUID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'202511060002'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Org</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Org</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'BPOP'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr7ifx:ClientApp/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr7ifx:ClientApp/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'CANALES'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Version</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Version</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Channel</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:Channel</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'CANALES'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'0002'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'CANALES'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'040'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:ClientDt</td>
      <td>Datetime</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:ClientDt</td>
      <td>Datetime</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'2025-10-06T09:29:35'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:IPAddr</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:IPAddr</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'W000735GCC05'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:SessKey</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'2'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1000211100'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:KeyAcctId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:KeyAcctId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'2'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Reverse</td>
      <td>Boolean</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:Reverse</td>
      <td>Boolean</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'false'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Language</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:Language</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'ES-CO'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:NextDay</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:NextDay</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'20251007 092935'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1000211100'</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/ACCOPENDT</td>
      <td>DateTime</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:EstablishDt</td>
      <td>DateTime</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Fecha de vencimiento CDT</td>
      <td></td>
      <td>2017-11-06T10:46:08</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/Tddetails/MATDT</td>
      <td>Datetime</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:DueDt</td>
      <td>DateTime</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Fecha de vencimiento CDT</td>
      <td></td>
      <td>2017-11-06T10:46:08</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/CUSTNAME</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:LegalName</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre Titular Principal Nuevo registrado</td>
      <td></td>
      <td>PEDRO</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/UIDNAME</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:ChkBkId</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de identificacion de titular Nuevo registrado</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/UIDVAL</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:ChkNum</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de identificacion de titular Nuevo registrado</td>
      <td></td>
      <td>12345678909</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/Jointholders[]/NAME</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/v1:JointholdersName[]/ifx:Name</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre Titular Adicional Nuevo</td>
      <td></td>
      <td>PEPE</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/Jointholders[]/UIDNAME</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/v1:JointholdersUidName[]/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Tipo de identificacion de titular Nuevo</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/Jointholders[]/UIDVAL</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/v1:JointholdersUidVal[]/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Numero de identificacion de titular Nuevo</td>
      <td></td>
      <td>12345678909</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/UDFDETAILS/FLDVAL</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:BalType</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Valor del UDF Naturaleza de FIRMAS</td>
      <td></td>
      <td>X</td>
    </tr>
    <tr>
      <td>/FCUBS_BODY/Cust-Account-Full/OPMODE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:NoteDetail</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Modo de operacion del CDT<br>Posibles Valores<br>S- Solo Hay un titular (Si el valor externo es nulo enviar este valor)<br>J- En Conjunto (Usar si se necesitan todas las firmas)<br>E- Cualquiera titular (Usar si se necesitan todas las firmas)</td>
      <td></td>
      <td>S</td>
    </tr>
</tbody>
</table>

### Mensaje Respuesta Error

| |
| --- |
| NameSpaces: <br>v1 = "urn://grupoaval.com/accounts/v1/"<br>ifx = "urn://grupoaval.com/xsd/ifx/"<br>v2 = "urn://grupoaval.com/xsd/ifx/v2/" |
|  |
<table border='1' cellspacing='0' cellpadding='5'>
  <thead>
    <tr><th colspan='14'>Mensaje Respuesta Erronea</th></tr>
    <tr>
      <th colspan='4'>Campo Destino <br>Backend</th>
      <th colspan='9'>Campo Origen <br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th>
      <th>Nombre</th><th>Tipo</th><th>Cardinalidad</th><th>Longitud</th><th>Formato</th><th>Procedimiento</th><th>Descripcion</th><th>Metodo de Ofuscamiento</th><th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Codigo de Respuesta<br>ERRORS -> FCUBS -> value.codeError</td>
      <td></td>
      <td>100</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:Severity</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Codigo IFX<br>ERRORS -> FCUBS -> value.severity</td>
      <td></td>
      <td>Error</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologacion</td>
      <td>Estado de la transaccion<br>ERRORS -> FCUBS -> value.descError</td>
      <td></td>
      <td>No es posible procesar la transaccion Comuniquese con la Entidad.</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo_Respuesta_HOST<br>Se mapea unicamente la parte numerica del codigo de la respuesta</td>
      <td></td>
      <td>GW-ROUT0003</td>
    </tr>
    <tr>
      <td>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/ECODE<br>FCUBS_RES_ENV/FCUBS_BODY/FCUBS_ERROR_RESP/ERROR[1]/EDESC</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:Status/ifx:AdditionalStatus/ifx:StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje_Respuesta_HOST<br>Se concatenan el codigo y la descripcion entregados por FC separados por ?::?</td>
      <td></td>
      <td>GW-ROUT0003::No data found for the service, operation and source combination</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:RqUID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:RqUID</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'202511060002'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Org</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Org</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'BPOP'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'CANALES'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:ClientApp/ifx:Version</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:ClientApp/ifx:Version</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Channel</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:Channel</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'CANALES'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankIdType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BankId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'0002'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:Name</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'CANALES'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'040'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:ClientDt</td>
      <td>Datetime</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:ClientDt</td>
      <td>Datetime</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'2025-10-06T09:29:35'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:IPAddr</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:IPAddr</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'W000735GCC05'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:SessKey</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'2'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1000211100'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:KeyAcctId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:KeyAcctId</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'2'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Reverse</td>
      <td>Boolean</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:Reverse</td>
      <td>Boolean</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'false'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:Language</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:Language</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'ES-CO'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:MsgRqHdr/v2:NextDay</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositResponse/v1:EndorsementCustomerDepositRs/ifx:MsgRqHdr/v2:NextDay</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'20251007 092935'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:GovIssueIdentType</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1'</td>
    </tr>
    <tr>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>v1:EndorsementCustomerDepositRequest/v1:EndorsementCustomerDepositRq/ifx:CustId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Es un eco del campo homologo del mensaje de la solicitud</td>
      <td></td>
      <td>'1000211100'</td>
    </tr>
  </tbody>
</table>

## Homologaciones

| Nombre de la BD: | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: | ESB_HOMOLOGATION |
| Si se guarda en cache indicar su nombre: | HOMOLOGATION |
| Indicar Atributo (NOM_ATTRIBUTE): | Canal |
| Campo a homologar: | Channel |

| Nombre de la BD: | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: | ESB_DATAIL_ERROR y ESB_ERROR |
| Si se guarda en cache indicar su nombre: | ERRORS |
| Indicar Atributo (NOM_ATTRIBUTE): | N/A |
| Campo a homologar: | StatusCode, Severity, StatusDesc |
