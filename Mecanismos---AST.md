# Tabla de Contenido

## Especificación Técnica Servicio: "SrvReturnBalanceSettleAccGMFAST" - "AddReturnBalanceSettleAccGMF"

## Información Mensajería
| No. | Nombre Servicio | Descripción Interfaz | Canal | Proveedor | Nombre Operación | Dominio |
| --- | --------------- | -------------------- | ----- | --------- | ---------------- | ------- |
| 1   | SrvReturnBalanceSettleAccGMFAST | Devolución de Saldo GMF a clientes con cuentas saldadas o por saldar  | SOFIA | AST | AddReturnBalanceSettleAccGMF | accounts |


## Información del Legado

| Servicio | GMF |
| -------------------------- | -------------------------- |
| Operación | updateUsingPOST |
| Entidad | AST |
| Plataforma | Backend Convenio |
| Protocolo | HTTPS |
| Formato | JSON |
| Modelo Consumo | Request/Reply Síncrono |

## Contexto de exposicion Backend

| Contexto                | /gmf/v0/gmf/update |
| ----------------------- | ------------------------------------------- |
| Seguridad               | HTTPS |
| Nombre MPG/WSP          | mpg.iib.to.ast.gmf.lgy.int |
|  Internal/External      | Internal |
| Contrato (WSDL/Swagger) | Swagger - ASTGMF.json |

## Mapeos

## Definicion Tecnica Mapeos				
| Servicio                  | GMF |
| ------------------------- | ------------------- |
| Operación                 | updateUsingPOST |
| Plataforma Origen         | ESB |
| Plataforma Destino        | AST |
| Protocolo                 | HTTPS |
| Formato                   | JSON |

## Mensaje Solicitud

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Solicitud</th>
    </tr>
    <tr>
      <th colspan="4">Campo Origen<br>ESB</th>
      <th colspan="10">Campo Destino<br>AST</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Ofuscamiento</th>
      <th>Método</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/codOficina</td>
      <td>String</td>
      <td>1</td>
      <td>1</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Código de la oficina en que se realiza el proceso.</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>332</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:RqUID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/idRegistro</td>
      <td>String</td>
      <td>1</td>
      <td>19</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Número autogenerado de identificación del registro.</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>20230415 111010</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:name</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/nomOficina</td>
      <td>String</td>
      <td>1</td>
      <td>15</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Nombre de la oficina en que se realiza el proceso.</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Centro</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/usuario</td>
      <td>String</td>
      <td>1</td>
      <td>20</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Documento del usuario en SOFIA que ejecuta el proceso</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>12354655664</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:BankInfo/ifx:BranchId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/trace/branchId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mapeo al valor del campo Origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>80</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:Channel</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/trace/channel</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Homologar a través de la funcion common.functions.global.cache.getDataHomologationCache con los parámetros: Constante 'FCUBS', constante 'Canal', mapeo campo origen, constante 'HOMOLOGATIONS'</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>CNL</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:IPAddr</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/trace/ipAddr</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mapeo al valor del campo Origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>10,200,157,5</td>
    </tr>
    <tr>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>JSON/Data/trace/reverse</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Constante</td>
      <td>Valor Constante "false"</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>false</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:RqUID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/trace/rqUID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mapeo al valor del campo Origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>112123123</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:UserId/ifx:GovIssueIdent/ifx:IdentSerialNum</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/trace/userId</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mapeo al valor del campo Origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>454546546</td>
    </tr>
    <tr>
      <td>v1:addRtnBcSettleAccGMFRequest/v1:RtnBcSettleAccGMFRq/ifx:MsgRqHdr/ifx:ClientDt</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/trace/workingDay</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>YYYYMMDD HHMMSS</td>
      <td>Mapeo</td>
      <td>Mapeo al valor del campo Origen en formato YYYYMMDD HHMMSS</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>20230415 111010</td>
    </tr>
  </tbody>
</table>


## Mensaje Respuesta
### Mensaje Respuesta Exitosa

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Respuesta Exitoso</th>
    </tr>
    <tr>
      <th colspan="4">Campo Destino<br>AST</th>
      <th colspan="10">Campo Origen<br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Ofuscamiento</th>
      <th>Método</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Codigo\_Respuesta\_IFX Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>0</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/Severity</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Severidad\_error.
	  Se homologa el valor del campo origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>SUCCESS</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Mensaje respuesta
	  Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Transaccion Exitosa</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/AdditionalStatus/StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo\_Respuesta\_HOST                                          
	  Se mapea únicamente la parte numérica del código de la respuesta</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>2011</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusDesc</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/AdditionalStatus/StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje\_Respuesta\_HOST                                      
	  Se concatenan el código y la descripción entregados por FC separados por “::”</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>GW-ROUT0003::No data found for the service, operation and source combination</td>
    </tr>
    <tr>
      <td>JSON/Data/trace/rqUID</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/ApprovalId</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Cuenta abono</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

### Mensaje Respuesta Error

<table border="1" cellspacing="0" cellpadding="5">
  <thead>
    <tr>
      <th colspan="14">Mensaje Respuesta Error</th>
    </tr>
    <tr>
      <th colspan="4">Campo Destino<br>Backend</th>
      <th colspan="10">Campo Origen<br>ESB</th>
    </tr>
    <tr>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Nombre</th>
      <th>Tipo</th>
      <th>Cardinalidad</th>
      <th>Longitud</th>
      <th>Formato</th>
      <th>Procedimiento</th>
      <th>Descripción</th>
      <th>Ofuscamiento</th>
      <th>Método</th>
      <th>Ejemplo</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Codigo\_Respuesta\_IFX Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>100</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/Severity</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Severidad\_error.
	  Se homologa el valor del campo origen</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>FAILURE</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Homologaciones</td>
      <td>Mensaje respuesta
	  Homologado previamente con tabla IFX</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>No es posible procesar la transaccion- Comuniquese con la entidad</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusCode</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/AdditionalStatus/StatusCode</td>
      <td>Long</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Codigo\_Respuesta\_HOST                                          
	  Se mapea únicamente la parte numérica del código de la respuesta</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>2011</td>
    </tr>
    <tr>
      <td>JSON/Data/HTTPResponseHeader/statusJSON/Data/HTTPResponseHeader/statusDesc</td>
      <td>String</td>
      <td>1</td>
      <td>N/A</td>
      <td>JSON/Data/body/Status/AdditionalStatus/StatusDesc</td>
      <td>String</td>
      <td>0..1</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>Mapeo</td>
      <td>Mensaje\_Respuesta\_HOST                                      
	  Se concatenan el código y la descripción entregados por FC separados por “::”</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>GW-ROUT0003::No data found for the service, operation and source combination</td>
    </tr>
  </tbody>
</table>

##Homologaciones
			
| Nombre de la BD:          | AUDITORIA |
| ------------------------- | ------------------- |
| Nombre de la tabla en BD: |  esb_homologation |
| Si se guarda en cache indicar su nombre: | HOMOLOGATIONS |
| Indicar Atributo (NOM_ATTRIBUTE): | Canal|
| Campo a homologar:        | Channel |