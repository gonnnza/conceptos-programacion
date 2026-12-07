sirve para saber dos cosas:

1. ¿Cuánto tiempo como mínimo necesitamos para terminar el proyecto?
    
2. ¿Qué tareas no podemos retrasar porque atrasarían todo el proyecto?

|Actividad|Duración|
|---|---|
|A. Diseñar la base de datos|2 días|
|B. Desarrollar backend|5 días|
|C. Integrar frontend|3 días|

El orden es:

**A. Base de datos (2 días)**

**B. Backend (5 días)**

**C. Frontend (3 días)**

Total: 2 + 5 + 3 = **10 días**.

Como todas dependen de la anterior, si cualquiera se retrasa, se retrasa el proyecto.

Esa es la **Ruta Crítica**.

---
Video

CPM 

Nos informa de las actividades necesarias para que nuestro proyecto concluya segun lo planificado

Con el metodo sabremos que actividades son escenciales para no atrasar el proyecto

ES / EF = Early Start / Finish
LS/ LF : Late Finish/Start
D : Duracion

sirve para calcular cuándo termina una actividad lo antes posible.
EF=ES+D

Para actividades con múltiples predecesoras inmediatas:
ESj = max(EFi)

sirve para calcular cuándo es lo más tarde que puede comenzar
LS=LF−D

Para actividades con múltiples sucesoras inmediatas:
LFi​=min(LSj​)


sirve para saber cuánto tiempo podés retrasar una actividad sin retrasar la fecha final del proyecto.
Holgura Total=LS−ES=LF−EF

Actividades crititcas : Aquellas cuya holgura total es = 0 cualquier retraso afecta de forma directa la fecha de entrega

