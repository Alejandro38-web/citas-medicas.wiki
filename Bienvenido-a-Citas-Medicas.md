## Wiki - Documentación de la Aplicación de Gestión de Citas Médicas
## Acerca de
Esta aplicación está diseñada para facilitar la gestión de citas en consultorios médicos, permitiendo registrar, consultar y modificar información de doctores, pacientes y citas.

## Características principales:
Registro y gestión de doctores.
Registro y consulta de pacientes.
Creación, modificación y eliminación de citas médicas.
Validación automática de archivos de base de datos.
Proyecto
Diagrama de fl Diagrama de flujo.pdf ujo de la entrega anterior

## Diagrama de Flujo del Proyecto:
El flujo del programa sigue los siguientes pasos principales:

## Inicio del programa.
# Validación de la estructura de archivos en db.
# Despliegue del menú principal:
# Gestión de Doctores.
# Gestión de Pacientes.
# Gestión de citas.
# Ejecución de la opción seleccionada.
# Cierre del programa.
## Descripción de clases:
## ClaseDBFileValidator
# Propósito: Verificar y crear la estructura de archivos en la carpeta db.
# Principales métodos:
# verificarOCrearArchivosDB(): Valida la existencia de archivos requeridos y los crea si faltan.
## ClaseApp
# Propósito: Clase principal que inicia la aplicación.
## Principales métodos:
# main(String[] args): Punto de entrada del programa.
## ClaseMenu
# Propósito: Mostrar y manejar las opciones del menú principal.
## Principales métodos:
# mostrarMenuPrincipal(): Despliega el menú principal.
# gestionarCitas(): Administra el flujo de operaciones relacionadas con citas.
## Guías
## Configuración del entorno
Instale [ [JDK 17](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) ] ( https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html ).
### Clona el repositorio del proyecto:
### git clone <https://github.com/Alejandro38-web/citas-medicas.git>
### cd <Gestion de citas medicas>
### Creación de un FAT JAR
Si deseas un JAR ejecutable con todas las dependencias:

# Configure una tarea de construcción en IntelliJ.
Alternativamente, usa:
./gradlew clean build  # Para Gradle
mvn clean package       # Para Maven
Validación de Archivos de Base de Datos
El sistema verificará automáticamente que la carpeta dbcontiene los archivos necesarios:

doctores.txt
pacientes.txt
citas.txt
Si no existe, el sistema los generará. Para esto, Estados Unidos:

DBFileValidator.verificarOCrearArchivosDB();
