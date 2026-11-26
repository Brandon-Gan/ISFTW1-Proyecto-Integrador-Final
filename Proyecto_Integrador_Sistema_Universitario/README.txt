SISTEMA UNIVERSITARIO
Plataforma de Gestión Académica y Trámites

1. DESCRIPCIÓN

Este proyecto consiste en un sistema universitario desarrollado en Python que permite administrar diferentes procesos académicos y administrativos mediante una interfaz gráfica.

El sistema cuenta con cuatro perfiles: estudiante, docente, personal administrativo y administrador.

2. TECNOLOGÍAS UTILIZADAS

- Python
- Tkinter
- SQLite
- Biblioteca sqlite3

3. CONTENIDO DEL PROYECTO

CodigoFuente/: contiene el código fuente del sistema y los archivos necesarios para su ejecución.

Documentacion/: contiene la documentación técnica y la tabla de trazabilidad.

Diagramas/: contiene los diagramas UML del proyecto.

Pruebas/: contiene el plan y los resultados de las pruebas.

Evidencias/: contiene las capturas de pantalla del funcionamiento del sistema.

ManualUsuario.pdf: explica cómo utilizar las diferentes funciones del programa.

README.txt: contiene información general e instrucciones del proyecto.

4. REQUISITOS

- Tener Python 3 instalado.
- Contar con Tkinter, incluido normalmente en las instalaciones de Python.
- Utilizar un sistema operativo compatible con Python.

5. INSTRUCCIONES DE EJECUCIÓN

1. Descargar o descomprimir el proyecto.
2. Abrir la carpeta CodigoFuente.
3. Ejecutar el archivo sistema_universitario.py desde una terminal con el comando:

python sistema_universitario.py

La base de datos SQLite se crea automáticamente al iniciar el programa por primera vez.

6. CUENTAS DE DEMOSTRACIÓN

Estudiante:
Correo: estudiante@uni.mx
Contraseña: Estudiante123

Estudiante:
Correo: ana@uni.mx
Contraseña: Estudiante123

Docente:
Correo: docente@uni.mx
Contraseña: Docente123

Personal administrativo:
Correo: tramites@uni.mx
Contraseña: Admin123

Administrador:
Correo: admin@uni.mx
Contraseña: Admin123

7. FUNCIONALIDADES PRINCIPALES

- Inicio de sesión según el tipo de usuario.
- Consulta de materias, calificaciones y adeudos.
- Registro y seguimiento de solicitudes de trámites.
- Consulta de grupos y registro de calificaciones.
- Generación de reportes académicos.
- Administración de usuarios y materias.
- Consulta de información general del sistema.

8. BASE DE DATOS

El sistema utiliza SQLite para almacenar la información. La base de datos se genera automáticamente cuando se ejecuta el programa y contiene las tablas necesarias para administrar usuarios, estudiantes, docentes, materias, inscripciones, calificaciones, solicitudes y adeudos.

9. CONSIDERACIONES

Este proyecto fue desarrollado con fines académicos como parte de las actividades de la asignatura de Ingeniería de Software.

Algunas funciones administrativas y académicas tienen un alcance limitado y pueden ampliarse en futuras versiones.

10. CONTROL DE VERSIONES

El código fuente del proyecto también se encuentra disponible en un repositorio de GitHub.

Enlace del repositorio: https://github.com/Brandon-Gan/ISFTW1-Proyecto-Integrador-Final.git