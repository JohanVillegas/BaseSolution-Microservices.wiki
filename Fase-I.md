# Descripción
_La primera fase esta relacionada a los componentes básicos de la arquitectura, esta centrada en conocer como se va formando cada capa y sus aspecto funcionales en su forma mas básica._

_Dicho esto vamos a ir especificando cada sección de cada proyecto, para así tener un nivel de comprensión desde el mas bajo nivel alta el mas alto._

# Contenido
### Capa Dominio
* Agrupar un Agregado
* Crear un clase base para **Entidad**
* Crear un clase base para **Enumerable**
* Crear un clase base para **Objeto Valor**
* Crear **Interfaz** para el **repositorio** de agregado
* Crear **Interfaz** para el **Unidad de trabajo**
* Crear **Interfaz** para el **Agregado Raíz**

### Capa Infraestructura
* Agregar entidad a **DbContext**
* Unidad de Trabajo
* Crear métodos de un **Repositorio**
* Inicializar y actualizar **Migraciones**
* Configuración de **entidad** por medio de **fluent API**

### Capa Aplicación
* Creación de **Comando**
* Creación de **Control de comando**
* **Comunicación** entre Comando y control de comando
* Creación de **Consulta**
* Creación de **Control de consulta**
* **Comunicación** entre Consulta y control de consulta
* Creación de **Modelos**

### API
* Creación de **Controlador**
* Configuración de servicios **Statup**
* Configuración de cadena de conexión **appsettings**

![Fase I - Estructura Base ](https://github.com/JohanVillegas/BaseSolution-Microservices/blob/master/img/Estructura%20Fase%20I.png)