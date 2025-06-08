![Aspose Words 5e340ac8-80b4-4ceb-b7bf-020db576d4dc 001](https://github.com/user-attachments/assets/7c595756-f899-47dc-80e3-18c72f26e2a0)

**TECNICATURA SUPERIOR EN DESARROLLO WEB  Y APLICACIONES DIGITALES**  

**Proyecto AquaMóvil**

Módulo: Iniciación a la Programación y Base de Datos

Proyecto: Sistema de gestión de servicios de lavado de autos a domicilio  
  
Integrantes:  

- González, Emilse   

- Luppi, Astrid 

- Picone, Abigail 

- Pirles, Irina 

- Pucheta, Mauricio 

- Villanueva Cassini, Vanessa Marcela 

**Objetivo:** 

La programación orientada a objetos busca reflejar elementos de la vida real mediante código, tomando en cuenta que cada objeto que nos rodea tiene características que le son propias. 

Los  objetos  que  buscamos  reflejar  pasan  a  llamarse  Clases,  teniendo  campos  de características y funciones. Estas Clases permiten que no repitamos código a lo largo de nuestro programa.

De esta manera, se ve la siguiente lógica: 

- Un bucle while para ejecución continua del módulo actual. 
- Ingreso por parte de los usuarios de la opción solicitada.
- Validación de esos ingresos para evitar errores.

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

**Repositorio GitHub**

Todos  los  integrantes  realizaron  múltiples  confirmaciones  (commits)  con  mensajes descriptivos, siguiendo convenciones de código limpio y modularidad.

[https://github.com/Proyecto-Integrador-I-ISPC/AquaMovil.git ](https://github.com/Proyecto-Integrador-I-ISPC/AquaMovil.git)

**Descripción del código en Python** 

1. **Importación de módulos**

Al inicio del archivo main.py, se importan los módulos necesarios: 

- **Módulos propios:** Se importan las clases que se han definido previamente (por ejemplo: Cliente, Empleado, Administrador). Esto permite crear instancias de cada tipo de usuario y acceder a sus métodos y atributos. 
- **Módulo datetime:** Se importa para obtener la fecha y hora actual desde la computadora. Esto puede usarse para registrar el momento de creación de un usuario o pedido, por ejemplo. 

2. **Instanciación de clases**

Luego de importar las clases, se crean instancias de cada una:

- Se  crean  **una  instancia  de  Cliente**,  **una  de  Empleado**  y  **una  de  Administrador**. 
- Instanciar significa crear un objeto a partir de una clase lo cual permite trabajar con datos concretos. Por ejemplo: cliente1 = Cliente(...). 

3. **Diccionarios de usuarios (estructura de almacenamiento)** 

Se definen tres diccionarios vacíos para almacenar los usuarios del sistema según su rol:

- diccionario\_clientes 
- diccionario\_empleados 
- diccionario\_administradores 

Cada uno de estos diccionarios servirá para almacenar múltiples usuarios, organizados según su rol. Inicialmente están vacíos, pero se agregan los objetos creados al principio (cliente, empleado y administrador), uno en cada diccionario.

4. **Menú principal del sistema**

Al ejecutar el programa, se despliega un menú con tres opciones:

1. Iniciar sesión 
1. Registrarse 
1. Salir 

**Opción 1 - Iniciar sesión** 

- Se le solicita al usuario que ingrese su **usuario y contraseña**. 
- El  sistema  busca  esos  datos  primero  en  el  **diccionario  de  clientes**,  luego  en  el  de **empleados** y por último en el de **administradores**. 
- Si no se encuentra ningún usuario con esas credenciales, se muestra un mensaje de error y se regresa al menú principal. 

**Opción 2 - Registrarse (como Cliente)**

- El sistema solo permite registrarse como **Cliente** (no como empleado ni administrador). 
- Se solicita al usuario que ingrese sus datos personales que coinciden con los atributos definidos en la clase Cliente (por ejemplo: nombre, DNI, teléfono, etc.). 
- Antes de aceptar el registro, el sistema realiza validaciones: formato y longitud del DNI, validez del número de teléfono, otros controles de consistencia. 
- Si  el  usuario  falla  8  veces  seguidas  al  ingresar  datos  válidos,  el  programa  se  cierra automáticamente. 
- Si el registro es exitoso, el nuevo cliente se guarda en el diccionario correspondiente y se regresa al menú principal. 

**Opción 3 - Salir** 

- Si el usuario selecciona esta opción, el programa finaliza su ejecución. 

**5. Menú según tipo de usuario** 

Una vez que el usuario inicia sesión correctamente, se muestran diferentes opciones 

**según su rol**:  

**Cliente:**

- Consultar datos personales. 
- Salir. 

Al seleccionar la primera opción, se ejecuta el método mostrar\_datos\_personales() definido en la clase Cliente.

**Empleado:**

- Consultar datos personales. 
- Salir. 

Los clientes y empleados tienen el mismo menú: solo pueden ver sus datos o salir.  

**Administrador:**

Tiene acceso a más funciones:

1. Consultar datos personales. 
2. Ver lista de clientes. 
3. Ver lista de empleados. 
4. Ver lista de administradores. 
5. Cambiar rol de un usuario a cliente. 
6. Cambiar rol de un usuario a empleado. 
7. Cambiar rol de un usuario a administrador. 
8. Eliminar un cliente. 
9. Eliminar un empleado. 
10. Eliminar un administrador. 
11. Salir. 

Actualmente, el **sistema no permite que el administrador cree nuevos usuarios,** ya que la consigna del proyecto establece que su rol debe limitarse a: consultar los registros de usuarios existentes, modificar el rol de los usuarios, eliminar usuarios del sistema.

El archivo main.py integra todos los componentes del sistema y controla el flujo principal de ejecución. Su diseño permite:

- Registrar nuevos usuarios  
- Autenticar el acceso según credenciales 
- Proporcionar diferentes niveles de acceso y funcionalidades según el rol del usuario 

Este enfoque modular y estructurado son las bases para futuras ampliaciones del sistema, como la incorporación de persistencia de datos, mejoras en la interfaz o nuevas funcionalidades.

**6. Módulo Administrador: Gestión de usuarios, control de roles y funcionalidad**

Permisos especiales para visualizar información, modificar roles y eliminar usuarios en un sistema basado en tres perfiles: Cliente, Empleado y Administrador. La clase Administrador forma parte central del sistema de gestión de usuarios. Su objetivo es otorgar a los administradores privilegios para **consultar información, modificar roles y eliminar usuarios** registrados en el sistema. El módulo del Administrador permite gestionar los distintos tipos de usuarios del sistema: **clientes**, **empleados** y **otros administradores,** si los hubiere. A continuación, se detallan sus componentes principales y funcionalidades:

**Importación de módulos**

Se importa el módulo datetime **Clase Administrador**

Esta clase representa a un usuario con permisos especiales para **consultar, modificar roles y eliminar otros usuarios** del sistema.

**Constructor (\_\_init\_\_)**

La clase Administrador se define con un método constructor \_\_init\_\_, que inicializa los siguientes atributos:

- id: Identificador único del administrador. 
- nombre: Nombre del administrador. 
- apellido: Apellido del administrador. 
- email: Correo electrónico. 
- clave: Contraseña de acceso. 
- CBU: Clave Bancaria Uniforme (obligatoria para administrar pagos). 
- alias: Alias de cuenta bancaria. 

Estos datos son fundamentales para la identificación del usuario administrador y para garantizar la validez de las operaciones que realiza dentro del sistema.

**Funcionalidades principales**

1. **Mostrar información**
- mostrar\_datos\_personales(): Muestra los datos del **administrador actual** (nombre, apellido, email, etc.). 
- mostrar\_clientes(): Lista todos los **clientes** registrados. 
- mostrar\_empleados(): Lista todos los **empleados** registrados. 
- mostrar\_administradores(): Lista todos los **administradores** existentes. 

2. **Cambiar roles de usuario**

El administrador tiene la capacidad de modificar el rol de los usuarios existentes:

**cambiar\_rol\_a\_administrador()**

- Transforma **clientes o empleados** en **administradores**. 
- Solicita y valida el **CBU y alias**, ya que los clientes no los ingresan al registrarse. 
- Actualiza correctamente el diccionario correspondiente. 

**cambiar\_rol\_a\_empleado()**

- Convierte **clientes o administradores** en **empleados**. 
- A los administradores se les solicita el **DNI y teléfono**. 
- A los clientes, el **alias y el CBU**. 
- Se realiza validación de los datos ingresados (longitud, tipo numérico, etc.). 

**cambiar\_rol\_a\_cliente()**

- Transforma **empleados o administradores** en **clientes**. 
- A los administradores se les solicita **DNI y teléfono**, que originalmente no poseen. 
- También se valida que los datos sean correctos antes de efectuar el cambio. 
3. **Eliminar usuarios**
- eliminar\_cliente(): Elimina un cliente si este existe en el sistema. Confirma previamente la existencia del email. 
- eliminar\_empleado(): Elimina un usuario  del diccionario de empleados si el email está registrado. 
- eliminar\_administrador(): Incluye una **validación extra**: 

  -No se puede eliminar al **primer administrador (dueño)**. -Solo este primer administrador puede eliminar a otros. 

**Estructura de almacenamiento**

Los datos de los usuarios se almacenan en **diccionarios** diferenciados:

- Las **claves** son los emails de los usuarios. 
- Los **valores** son los objetos o instancias correspondientes (cliente, empleado o  administrador).

**Conclusión**

El sistema cumple con las funciones básicas solicitadas, como registro, inicio de sesión y gestión de usuarios. La estructura del programa fue pensada de forma modular, utilizando clases, diccionarios e instancias que permiten una organización clara del código. Este desarrollo representa una primera versión funcional que deja abierta la posibilidad de múltiples mejoras a futuro. Estas ampliaciones  permitirían  escalar  el  sistema  y  hacerlo  más  completo,  seguro  y  amigable. Reconocemos que se utilizaron bucles con anidamiento profundo, lo cual podría afectar la legibilidad y  el  mantenimiento.  En  versiones  posteriores,  se  buscará  refactorizar  el  código,  identificando patrones  repetitivos  para  encapsularlos  en  funciones  reutilizables,  organizarlos  en  módulos separados  y  centralizar  la  ejecución  en  una  función  principal  (main),  favoreciendo  así  la escalabilidad y limpieza del sistema.