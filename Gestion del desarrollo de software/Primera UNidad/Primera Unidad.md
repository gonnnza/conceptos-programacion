# Gestion del desarrolo de  software

## Que es Gestion de desarrollo de software?
Es la parte de admininistracion/ Organizacion del proyecto

**Gestión de Desarrollo de Software consiste en organizar, planificar, coordinar y controlar el trabajo necesario para desarrollar software y cumplir los objetivos del proyecto.**

## Donde nace un proyecto?

Primero hay que Entender la necesidad y el problema que vamos a resolver
![[Pasted image 20260921132739.png]]
### Ejemplo con una peluquería

Necesidad: La peluquería necesita gestionar mejor sus turnos.

Problema: Los turnos se anotan en un cuaderno y se superponen, generando clientes insatisfechos.

Idea: Crear una aplicación web para reservar turnos.

Oportunidad: La peluquería quiere digitalizarse y ahora dispone de recursos para hacerlo.

Propuesta de valor: Permitir reservas online y reducir los errores de asignación de turnos.

Proyecto: Desarrollar, probar y poner en funcionamiento la aplicación.

## Que es un proyecto?

Esfuerzo temporal  para crear  un  producto , servicio o resultado unico



## Que es una operacion?

Esfuerzo continuo para mantener funcionando el negocio o sistema

Una vez terminado el desarrollo inicial de una aplicación, el mantenimiento continuo normalmente forma parte de las operaciones. Sin embargo, una gran migración o una renovación importante del sistema puede organizarse como un nuevo proyecto.
## Que es gestionar un proyecto?

Significa definir que se hara, como, cuando , con quien y con que recursos y luego gestionar si cumpliendo lo acordado

El gestor debe coordinar:

- Objetivos: qué se quiere conseguir.
- Planificación: qué tareas hay que realizar.
- Personas: quién hace cada tarea.
- Tiempo: cuándo se debe entregar.
- Costos: qué recursos económicos se necesitan.
- Riesgos: qué podría salir mal.


## Trade-off

Situacion en la que mejorar o aumenta algo implica sacrificar o modificar otra cosa

### Ejemplo

El cliente dice:

 "Quiero 15 funcionalidades más, pero la fecha de entrega no cambia y el presupuesto tampoco".

### Restricciones 

* alcance
* tiempo
* costo
* calidad
* recursos 
* riesgos

## Caracteristicas del software

* Es Intangible -> NO podes tocar codigo esto causa que las lineas de codigo no significa realmente cuanto se avanzo, Hay que realizar pruebas, funcionalidades terminadas , revisiones y otros indicadores
* Es maleable -> Puede modificarse relativamente facil
* Es complejo -> puede tener miles de clases, muchas reglas de negocio, etc
* Conformable -> Suele tener que integrase con sistemas existentes, hardware, APIs, normativas y tecnologias que no controla 
* Reproducirlo Cuesta poco -> Una vez se realiza un programa hacer una copia es mas barato

## Ley de brooks

Agregar personas a un software retrasado puede hacer que se retrase mas , Osea no garantiza acelarlo y puede aumentar la demora.

Ya que hay que capacitarlos y eso lleva tiempo

## Modelos de desarrolo de software 

(Ciclos de vida)

### Modelo en cascada -> Secuencial ![[Pasted image 20260921135723.png]]
* Ventaja: permite organizar y documentar claramente cada etapa.
* Desventaja: si el cliente cambia mucho los requisitos, volver atrás puede ser costoso.

### Modelo incremental

El producto se construye en partes o versiones (incrementos)

![[Pasted image 20260921164530.png]]

Ejemplo:

- Primera versión: registro e inicio de sesión.
- Segunda versión: reservas.
- Tercera versión: pagos.
- Cuarta versión: reportes.

### Desarrollo agil

Divide un proyecto en partes pequeñas para entregar resultados rapidos , tener facil adaptabilidad a cambios y colaboracion constante de los equipos y del cliente.

## Que es un Riesgo ?

Evento o condicion incierta que si ocurre puede afectar al proyecto de forma negativa o positiva

riesgo != problema porque es el riesgo puede ocurrir el problema ya esta ocurriendo

## Que es la incertidumbre?

Falta de conocimiento o informacion suficiente sobre lo que va a suceder

Al iniciar un proyecto no siempre sabemos:

- Cuánto va a tardar cada tarea.
- Si la tecnología elegida funcionará bien.
- Qué cambios pedirá el cliente.
- Qué problemas surgirán en producción.

La gestión no elimina toda la incertidumbre. Busca reducirla a un nivel aceptable para poder tomar decisiones.


## Viabilidad inicial 

Antes de gastar tiempo y dinero hay que ver si el proyecto es viable

Es posible y conveniente realizar este proyecto?

- Técnica: ¿tenemos conocimientos y tecnología para hacerlo?
- Económica: ¿los beneficios justifican los costos?
- Operativa: ¿la organización podrá usar y mantener la solución?
- Legal: ¿cumple las leyes y regulaciones aplicables?
- Temporal: ¿es posible entregarlo dentro del plazo?
## Planificación Justo a Tiempo

### Cero planificación

Problema:
- no conocemos bien el objetivo;
- aparecen cambios constantemente;
- hacemos cosas innecesarias;
- aumentan los riesgos.

### Exceso de planificación

Problema:

- gastamos mucho tiempo;
- los requisitos pueden cambiar;
- podemos caer en **parálisis por análisis**.

**Just-in-Time Planning → planificar lo necesario cuando corresponde**

## Producto, Proceso, Proyecto

Producto -> El resultado (Appointmee)
Proceso -> Como lo hacemos  (Analizar → diseñar → programar → probar → desplegar)
Proyecto →Esfuerzo temporal para hacerlo


## Contexto organizacional 
Lo que ocurre en una empresa puede afectar al pryecto
- presupuesto;
- estrategia;
- cultura;
- políticas;
- estructura;
- prioridades.

Capaz un proyecto posible podria no ser conveniente para una organizacion

## Rol de gestor
Su objetivo es conseguir que el equipo pueda avanzar hacia los objetivos de el proyecto

Gestiona : 
- alcance;
- tiempo;
- costos;
- calidad;
- riesgos;
- personas;
- comunicación;
- interesados.

## Scope Creep 

El alcance del proyecto empieza a crecer de manera descontrolada

Por ejemplo:

> Una app de turnos debe permitir:
> 
> - Registrarse
> - Iniciar sesión
> - Reservar turnos
> - Cancelar turnos

Eso es el alcance original.

Durante el desarrollo empiezan a aparecer pedidos nuevos:

> "¿Y si agregamos pagos?"  
> "¿Y si agregamos notificaciones?"  
> "¿Y si hacemos estadísticas?"  
> "¿Y si agregamos un chat?"

El problema no es agregar mas funcionalidades, el problema es mantener la misma fecha de entrega, mismo presupuesto , recursos, planificacion

## Project Charter

Documento inicial que formaliza el proyecto

Sirve para establecer cosas como:

- propósito;
- objetivos;
- alcance inicial;
- interesados;
- responsable;
- restricciones;
- riesgos iniciales.

## Incertidumbre inicial

### Conocidos

Sabemos que existen y tenemos informacion

### Pendientes

Todavia necesitamos obtener informacion

### Supuestos 

Decidimos asumir algo como verdadero

### Supuestos ocultos

Pueden convertirse en riesgos que  nunca identificamos

