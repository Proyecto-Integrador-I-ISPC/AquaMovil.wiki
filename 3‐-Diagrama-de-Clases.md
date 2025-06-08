**Diagrama de Clases**

El sistema se diseñó bajo principios de la Programación Orientada a Objetos, con clases que representan a los actores y procesos principales del negocio.

![Aspose Words 5e340ac8-80b4-4ceb-b7bf-020db576d4dc 002](https://github.com/user-attachments/assets/fbe41ecc-0a10-495d-9f51-c0cf662ea55f)

**Documentación del Diseño del Diagrama de Clases**

El diseño contempla una estructura modular y escalable, basada en objetos. Se definieron clases con atributos y métodos claros, diferenciando responsabilidades y funciones según el rol del usuario (cliente, empleado, administrador).

|Clase|Descripción|Métodos Principales|
| - | - | - |
|Cliente|Representa al usuario que solicita servicios.|solicitar\_servicio(),  cancelar\_servicio(), pagar(), actualizar\_datos() |
|Empleado|Encargado  de  aceptar  y  realizar servicios.|filtrar\_pedidos()filtrar\_servicios(), aceptar\_pedido(),cancelar\_servicio(), marcar\_pedido\_como\_finalizado(), |
|Administrador|Supervisa y gestiona el sistema.|crear\_servicio(),eliminar\_servicio(),  marcar\_pedido\_como\_finalizado(), cancelar\_pedido(),flitrar\_servicio(), filtrar\_pedido(), filtrar\_empleado()|
|Pedido|Contiene los datos de un servicio solicitado.|No  especificados  en  esta  instancia  del proyecto |
|Servicio|Define el tipo y precio del servicio.|No  especificados  en  esta  instancia  del proyecto |
|Pago|Registro de la transacción asociada a un pedido.|No  especificados  en  esta  instancia  del proyecto |
|Vehículo|Información  del  automóvil  del cliente.|No  especificados  en  esta  instancia  del proyecto |