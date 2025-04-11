# Diagrama de Flujo

![Diagramas de flujo - Página 1](https://github.com/user-attachments/assets/1ec43693-83c3-46fd-baf8-e8040bbac403)

## Elementos clave del diagrama de flujo

Para este proyecto, el diagrama de flujo podría incluir los siguientes pasos principales:

1.	Inicio → El usuario ingresa a la aplicación.
2.	Autenticación → Se verifica si el usuario tiene acceso (operador, supervisor o técnico).
3.	Registro de anomalías → Si es un operador o supervisor, puede registrar una anomalía.
4.	Aprobación de anomalías → Si es supervisor, puede revisar y aprobar anomalías.
5.	Programación de mantenimiento → Si es técnico, puede programar tareas de mantenimiento.
6.	Ejecución de mantenimiento → Se completan las tareas programadas.
7.	Generación de reportes y cierre de tareas.
8.	Fin. 


# Diagrama de Bloques

![_Diagrama de flujo (1)](https://github.com/user-attachments/assets/816fbaa4-f478-4fa3-87f5-f9b4ab9411b9)

## Componentes Clave

1.	Módulo de Login y autenticación: Para validación de usuario y asignación de roles: operador, supervisor o técnico.

2.	Módulo de Registro de Anomalías: Para que operadores y supervisores puedan ingresar reportes.

3.	Módulo de Programación de Mantenimiento: Para organizar y priorizar actividades correctivas y preventivas.

4.	Módulo de Seguimiento: Para que los técnicos visualicen tareas pendientes y el historial de mantenimientos.

5.	Módulo de Reportes y alertas: Permite generar reportes sobre actividades concluidas, tiempos de mantenimiento etc.
Notificación a los técnicos sobre nuevas tareas o anomalías importantes.


# Diagrama de Clases UML

![Clase UML - Página 5 (1)](https://github.com/user-attachments/assets/b962df56-d4fc-4fb4-90cc-fdb633fb6223)

## Resumen de Relaciones UML

✔️ Herencia (Generalización)

* Usuario tiene subclases Operador, Supervisor, Técnico y Administrador

✔️ Asociaciones (Relaciones entre clases)

1.	Anomalía se registra por un Usuario y es aprobada por un Supervisor.
2.	Mantenimiento es realizado por un Técnico.
3.	Historial guarda acciones de Usuario sobre Anomalía y Mantenimiento.
4.	Notificación se envía a Usuario cuando hay eventos importantes.
