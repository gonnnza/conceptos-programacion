## Mision Objetivos y propuesta

MIsion : Explica el proposito general

> "Facilitar la gestión de turnos ."

Objetivo: Algo concreto que queremos conseguir

> "Permitir que los clientes reserven turnos online."

Propuesta de valor : Beneficio que nos diferencia

>"Reducir los errores de reserva y ahorrar tiempo administrativo."

## Objetivos Smart


- **S — Specific:** qué se quiere lograr exactamente.
- **M — Medible:** cómo se va a medir si se logró.
- **A — Alcanzable:** que sea posible de conseguir.
- **R — Relevante:** que tenga sentido y aporte al objetivo del proyecto.
- **T — Temporal:** que tenga un plazo definido.

Ejemplo:

> ❌ "Mejorar la velocidad de la aplicación."

No es suficientemente SMART porque no dice **cuánto**, ni **para cuándo**.

> ✅ "Reducir el tiempo promedio de respuesta de la API de 500 ms a menos de 200 ms antes del 30 de noviembre."

## Indicadores economicos

##### ROI -> Return on Investment 

Mide el retorno obtenido respecto de la inversion

##### TCO -> Total Cost of Ownership

Costo total de tener y mantener una solucion

Abarca :
- servidores;
- desarrollo;
- licencias;
- mantenimiento;
- soporte;
- actualizaciones;
- operación.

##### Payback 

Cuanto tarda en recuperarse la inversion

##### NPV-> Valor actual neto
Evaluar economicamente inversiones considerando el valor temporal del dinero 

## StakeHolders

Alguien que puede afectar al proyecto o verse afectado por el 


## Matriz Poder/interes

Sirve para definir como gestionar a cada stakeholder

![[Pasted image 20260921191246.png]]

## Requisito

Que debe hacer o como debe comportarse el sistema

 **Requisito funcional -> que hace el sistema**
**Requisito No funcional -> como debe funcionar o una restriccion/calidad**

## Atributos de calidad 

(ISO / IEC 25010) -> Estandar internacional que define un modelo para evaluar la calidad del software

Algunos importantes:

- rendimiento;
- seguridad;
- fiabilidad;
- mantenibilidad;
- usabilidad;
- compatibilidad;
- portabilidad.

Ejemplo:

> "El sistema debe soportar 10.000 usuarios simultáneos."

> Describe  **rendimiento/capacidad.**

## Priorizacion 

No podemos desarrollar todo al mismo tiempo

MoSCow -> Tecnica para priorizar

MUST -> DEBE ESTAR

SHOULD -> DEBERIA ESTAR

COULD ->  PODRIA ESTAR

WONT -> NO ESTARA EN ESTA VERSION


## Trazabilidad

Matriz de trazabilidad de requisitos (RTM) permite conectar.

![[Pasted image 20260921193014.png]]

![[Pasted image 20260921193022.png]]

## Criterios de aceptacion 

Que debe cumplirse para considerar aceptada una funcionalidad 

Formato GHERKIN
DADO que...
CUANDO...
ENTONCES...

Ejemplo 
DADO que el usuario tiene saldo suficiente
CUANDO realiza un pago de $10.000
ENTONCES la transacción debe aprobarse

## DoR, Acceptance Criteria y DoD


### Dor -> Definition of Ready

La tarea esta lista para empezar?

### Acceptance Criteria 

Que comportamiento debe cumplirse?

### DoD -> Definition of Done

Cuando esta terminada una tarea?

## Alcance 

Que esta dentro y que esta afuera del proyecto

In Scope -> Incluido

Out Scope -> Excluido

## MVP

Minimo Producto viable

Version minima del proyecto que permite entregar el valor real y aprender de usuarios reales

**Es Funcional**

## Prototipo

Explorar/ Demostrar una solucion o experiencia

**Puede no ser funcional**

## Prueba de concepto

Es tecnicamente posible hacer esto?

**Todo conceptual**


## Vertical Slice

Hacer toda una funcionalidad completa 
en vez de hacer todo el backend, todo el front y toda la bdd

## Supuestos, restricciones y dependencias

Supuesto -> Algo que creemos que se cumple
>"Suponemos que Mercado Pago estará disponible."

Restriccion -> Algo que limita el proyecto
>"Tenemos solamente 2 meses."

Dependencia -> Algo que necesitamos de otro elemento/persona/sistema

necesitamos que el proveedor nos entregue la API

## Entregables

Algo que el proyecto debe producir

Puede ser:

### Software

- aplicación;
- API;
- base de datos.

### Documentación

- manual;
- arquitectura;
- documentación técnica.

### Calidad

- reportes de pruebas;
- resultados de QA.

### Operaciones

- scripts de deployment;
- runbooks;
- backups;
- dashboards.

## Scope BaseLine

Es el Alcance oficial y aprobado del proyecto

Sirve para comparar lo que se acordo hacer y lo que se esta haciendo

Está formada por:

- **Project Scope Statement** → qué incluye y qué no incluye el proyecto.
- **EDT/WBS** → descompone el trabajo del proyecto en partes más pequeñas.
- **Diccionario de la EDT** → explica en detalle cada elemento de la WBS.

## Control de cambios

### 1. Solicitud de cambio

Se registra.

### 2. Análisis de impacto

Preguntamos:

- ¿cuánto tiempo agrega?
- ¿cuánto cuesta?
- ¿qué riesgos genera?
- ¿afecta arquitectura?
- ¿afecta calidad?

### 3. Evaluación

Se decide si se aprueba o rechaza.

### 4. Actualización

Si se aprueba:

- se actualiza alcance;
- WBS;
- estimaciones;
- planificación;
- baseline.