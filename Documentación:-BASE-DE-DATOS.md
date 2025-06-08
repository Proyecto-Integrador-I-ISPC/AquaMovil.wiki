![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 001](https://github.com/user-attachments/assets/0fdf2746-2436-446d-9801-9e92c560d2df)

**TECNICATURA SUPERIOR EN DESARROLLO WEB  Y APLICACIONES DIGITALES**  

**Proyecto AquaMóvil**

Módulo: Iniciación a la Programación y Base de Datos

Proyecto: Sistema de gestión de servicios de lavado de autos a domicilio 

Integrantes:  

González, Emilse   

Luppi, Astrid 

Picone, Abigail 

Pirles, Irina 

Pucheta, Mauricio 

Villanueva Cassini, Vanessa Marcela 

Objetivo: 

El presente documento tiene como finalidad detallar el diseño lógico de la base de datos para un sistema de gestión de lavado de autos a domicilio. El sistema permite registrar usuarios (clientes,  empleados  y  administrador),  sus  vehículos,  realizar  pedidos  de  lavado,  asignar empleados, gestionar pagos y servicios. El modelo fue representado inicialmente mediante un diagrama entidad-relación (ER) y posteriormente traducido a un modelo relacional implementable en SQL.

**Modelo DER**

![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 002](https://github.com/user-attachments/assets/f48f1c70-158f-4de6-93bf-db661691ebc1)

**Descripción del Diagrama Entidad-Relación (DER)** 

El DER representa el modelo conceptual del sistema AquaMóvil. Este modelo fue diseñado para reflejar las entidades reales del negocio (clientes, empleados, vehículos, pedidos, pagos, servicios, administrador) y las relaciones entre ellas. Se aplicaron las reglas de cardinalidad (1:1, 1: N, N:1) para representar cuántas instancias de una entidad pueden estar relacionadas con otras.

**Relación CLIENTES – VEHÍCULOS** 

Un cliente puede tener uno o varios vehículos (1: N), pero un vehículo no puede pertenecer a varios clientes. Esto se refleja en la relación 'Tienen', con una clave foránea dni\_cliente en la entidad VEHÍCULOS.

**Relación CLIENTES – PEDIDOS** 

Cada cliente puede realizar un pedido y cada pedido corresponde a un único cliente por vehículo. Esta relación 1:1 está modelada con la FK dni\_cliente en la entidad PEDIDOS. Es decir que cada cliente realizará un pedido por vehículo al margen si necesita lavar varios vehículos al mismo tiempo.

**Relación EMPLEADOS – PEDIDOS** 

Los empleados son quienes toman los pedidos. Un empleado puede tomar muchos pedidos por día, pero cada pedido es tomado por un solo empleado. Relación 1: N representada con la FK dni\_empleado en PEDIDOS. Aquí se hizo la suposición acerca de que, si era un vehículo grande, por ejemplo, un camión se iban a necesitar dos o más empleados para este pedido. Se decidió considerar este supuesto por fuera del sistema (entre empleados) o en otra etapa de desarrollo del proyecto.

**Relación SERVICIOS – PEDIDOS** 

Cada pedido corresponde a un servicio. La relación es 1:1. Aquí se hizo la suposición que en otra etapa del desarrollo del proyecto se podrán agregar los tipos de servicios como, por ejemplo: básico (solo exterior), completo (interior, exterior) y Premium (interior, exterior y pulido y encerado)

**Relación PAGOS – PEDIDOS** 

Cada pedido tiene un único pago asociado (1:1). Esto garantiza integridad entre el servicio brindado y el pago realizado, representado con la FK id\_pedido en la entidad PAGOS. Aquí se propuso que para otra instancia del desarrollo del proyecto se podrán agregar diferentes formas de pago: efectivo, transferencia, tarjeta de débito, crédito, código QR.** 

**Relación ADMINISTRADOR – SERVICIOS** 

Cada servicio es gestionado por un administrador. Relación 1: N donde un administrador puede haber creado o gestionado múltiples servicios.

**Relación ADMINISTRADOR – EMPLEADOS** 

Representa que los empleados están bajo supervisión de un administrador. La relación es de N:1 es decir, muchos empleados son gestionados por un administrador.

**Entidad DIRECCIONES –EMPLEADOS** 

Se creó una entidad separada para la dirección del empleado para cumplir con la Tercera Forma Normal (3FN) y evitar redundancia. Cada empleado tiene una única dirección, representada con la FK id\_direccion en EMPLEADOS. En un principio, no estaban discriminados los atributos de calle, número, barrio, localidad, etc., sino que las “direcciones” aparecían repetidas en varias entidades diferentes.

**Modelo Relacional** 

El modelo relacional fue construido en base al DER, asegurando consistencia y estructura normalizada hasta 3FN. Incluye entidades como Clientes, Vehículos, Empleados, Pedidos, Pagos, Servicios y Administrador. El modelo incluye tablas con claves primarias (PK), claves foráneas (FK), atributos correctamente normalizados y tipos de datos apropiados. 

![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 003](https://github.com/user-attachments/assets/1416f48a-cdc2-4962-a3a9-e6d1fd81edf8)

**Descripción del Modelo Relacional**

1. **Cliente**

Contiene los datos personales de cada usuario que solicita servicios a través del sistema.

**Campos:**

- id\_cliente (PK): Identificador único. 
- nombre 
- apellido 
- email: Se asumió que es único. 
- clave 
- teléfono 
- fecha\_registro: Fecha de alta. 

*Supuestos: explicación* 

Un cliente puede tener múltiples vehículos registrados (relación uno a muchos). Se puede desactivar un cliente (estado), sin borrarlo. 

2. **Vehículo** 

Representa los autos registrados por los clientes. **Campos:**

- patente (PK) 
- dni\_cliente (FK) 
- marca 
- nombre 
- modelo 
- color 
- tipo 

*Supuestos: explicación*

Un cliente puede registrar más de un vehículo. Cada vehículo pertenece a un solo cliente. 

3. **Empleado** 

Contiene los datos de los trabajadores que realizan los lavados.

**Campos:**

- dni\_empleado (PK) 
- id\_direccion(FK) 
- nombre 
- apellido 
- email 
- clave 
- telefono 
- fecha\_ingreso 
- estado 
- cvu\_empleado 
- alias\_empleado 

*Supuestos: explicación* 

Cada pedido es atendido por un único empleado. Pero un empleado puede atender varios 

pedidos. 

4. **Administrador** 

Representa al personal con acceso de control en el sistema. **Campos:**

- id\_administrador (PK) 
- nombre 
- apellido 
- email 
- clave 
- cvu\_administrador 
- alias\_administrador 

*Supuestos:* *explicación* 

Los administradores no realizan lavados ni pedidos. 

5. **Servicio*** 

Define los tipos de lavado ofrecidos.

**Campos:**

- id\_servicio (PK) 
- tipo\_servicio (en una próxima etapa podrán ser, por ejemplo, una lista que incluya básico, completo y premium)  
- descripcion 
- precio 

*Supuestos: explicación* 

Un pedido tiene un único servicio asignado. 

6. **Pago*** 

Registra los pagos efectuados por los clientes. **Campos:**

- id\_pago (PK) 
- id\_pedido (FK) 
- tipo\_pago  
- monto 
- fecha\_pago 
- estado\_pago 

*Supuestos: explicación*

Cada pedido tiene un único pago asociado. No se modeló la relación muchos a muchos entre pedidos y pagos, ya que se asumió una transacción por pedido. 

7. **Pedido** 

Es la entidad central que vincula a cliente, servicio, empleado y pago. **Campos:**

- id\_pedido (PK) 
- dni\_cliente (FK) 
- dni\_empleado(FK) 
- id\_servicio (FK) 
- patente (FK) 
- fecha\_pedido 
- provincia 
- localidad 
- barrio 
- calle 
- altura 
- piso 
- estado 
- observaciones 

*Supuestos: explicación*

Un pedido está asociado a un solo cliente, un servicio y un pago. Si bien en escenarios reales podría haber más complejidad (por ejemplo, múltiples pagos o empleados), se simplificó para facilitar el desarrollo inicial. 

8. **Dirección empleado** 

Representa la dirección de cada empleado **Campos:**

- id\_direccion(PK) 
- provincia 
- localidad 
- calle 
- altura 
- piso 

*Supuestos: explicación*

Esta tabla se relaciona con la tabla Empleados mediante una clave foránea que permite asociar a cada empleado con su respectiva dirección.

**Normalización**

Se  aplicó  el  proceso  de  normalización  hasta  la  Tercera  Forma  Normal  para  evitar redundancia de datos y asegurar dependencia funcional directa entre atributos y claves primarias. 

**SCRIPTS** 

**DDL** 

![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 007](https://github.com/user-attachments/assets/f23729e0-ee33-482a-a222-6f91c4cc96e4)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 008](https://github.com/user-attachments/assets/ca106d36-39af-43de-9cc8-72ea9b9e7a66)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 009](https://github.com/user-attachments/assets/2538e217-0095-4ce0-b491-4758649152bf)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 010](https://github.com/user-attachments/assets/52d10397-2ff1-4481-b368-0b1bc0815426)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 004](https://github.com/user-attachments/assets/3071061f-f471-415d-96f8-89cbffb090eb)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 005](https://github.com/user-attachments/assets/6e46900c-1b65-4758-9c12-bbf3776c324a)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 006](https://github.com/user-attachments/assets/abdffc7b-56ce-46c8-a16e-8f8044466dba)

**DML** 

![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 013](https://github.com/user-attachments/assets/44a73b02-dac2-4057-b29c-4ed35c77e195)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 014](https://github.com/user-attachments/assets/cc8dc258-0d6c-42e9-b4e3-a659143eb371)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 011](https://github.com/user-attachments/assets/a91de43e-fb72-4032-a7bb-1ba1a2c194a4)
![Aspose Words 9dc317a8-c320-4ccf-8329-d20bb6dd2ce4 012](https://github.com/user-attachments/assets/e763f1e3-c326-445a-b5c2-0d5ccd60beff)

En conclusión, el modelo entidad-relación y el modelo relacional diseñados para AquaMóvil cumplen con los requisitos funcionales actuales del sistema, asegurando integridad y normalización hasta la Tercera Forma Normal. No obstante, existen oportunidades de mejora y ampliación, como incorporar mayor flexibilidad en las formas de pago, permitir múltiples servicios por pedido o contemplar asignación colaborativa entre empleados. Estas mejoras podrán implementarse en futuras iteraciones del sistema. Si bien el modelo actual es sólido y funcional, queda abierta la posibilidad de futuras mejoras y ampliaciones que acompañen el crecimiento y la evolución del sistema.