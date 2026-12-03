## Que es la arquitectura de software?

Representa las decisiones estructurales importantes del sistema

La arquitectura permite entender:

- componentes;
- relaciones;
- tecnologías;
- comunicaciones;
- decisiones importantes.

![[Pasted image 20260921200834.png]]

## Arquitectura como herramienta de gestion 

No sirve solamente para programadores.

También ayuda a:
- comunicar el sistema;
- identificar riesgos;
- estimar trabajo;
- dividir responsabilidades;
- analizar costos;
- tomar decisiones.

Modelo C4

C1 -> Contexto

¿Quién utiliza el sistema y con qué otros sistemas interactúa?

![[Pasted image 20260921201420.png]]

C2 -> Container

Las partes del sistema


![[Pasted image 20260921201432.png]]

C3 -> Component

Zoom sobre un container

C4 -> Code

Muestra elementos del código, como:

- clases;
- interfaces;
- relaciones.

## Diagramas de apoyo

### Diagramas de secuencia

Como interactuan diferentes componentes a lo largo del tiempo

Es especialmente útil cuando hay:

- varios servicios;
- APIs;
- eventos;
- llamadas distribuidas;
- autenticación compleja.

Documentacion cadaver -> documentacion que nadie usa y queda desactualizada

Usuario
   ↓
Frontend
   ↓
Backend
   ↓
Mercado Pago
   ↓
Backend
   ↓
Frontend

### Diagrama de estados

Muestra los estados que puede pasar una entidad

![[Pasted image 20260921201908.png]]

### Diagrama de flujo 

Proceso o algoritmo con decisiones

![[Pasted image 20260921202215.png]]

| Diagrama  | Sirve para                   |
| --------- | ---------------------------- |
| Secuencia | Interacciones en el tiempo   |
| Estados   | Ciclo de vida de una entidad |
| Flujo     | Proceso/algoritmo/decisiones |


## Descomposicion

Divide and conquer -> Un sistema enorme es dificil de gestionar

Entonces lo dividimos

E-Commerce
├── Usuarios
├── Catálogo
├── Carrito
├── Pagos
└── Pedidos

Así podemos:

- estimar;
- asignar responsabilidades;
- controlar;
- reducir riesgos.

## Product Scope 

Caracteristicas que tendra el producto 
Ejemplo:

- login;
- carrito;
- pagos;
- catálogo.
## Project Scope

Todo el trabajo necesario para llegar a ese producto

Incluye:

- desarrollo;
- pruebas;
- documentación;
- CI/CD;
- infraestructura;
- deployment;
- gestión.

## EDT / WBS

Estructura de Desglose del trabajo (Work Breakdow Structure)

**Regla del 100% ** -> Debe contener el 100% del trabajo necesario del proyecto



Estructura jerarquica que divide todo el trabajo del proyecto

1. E-Commerce
│
├── 1.1 Backend
│   ├── 1.1.1 Usuarios
│   ├── 1.1.2 Productos
│   └── 1.1.3 Pagos
│
├── 1.2 Frontend
│   ├── 1.2.1 Catálogo
│   └── 1.2.2 Carrito
│
└── 1.3 QA
    ├── 1.3.1 Tests unitarios
    └── 1.3.2 Tests de carga



**Paquete de trabajo** -> Unidad mas pequeña de la EDT que podemos gestionar

Debe ser:

- claro;
- estimable;
- asignable;
- acotado.

Ejemplo:

> "Implementar endpoint POST /usuarios."

Es mucho más manejable que:

> "Hacer backend."

El material menciona como referencia la regla **8/80**:

> un paquete de trabajo debería estar aproximadamente entre 8 y 80 horas de trabajo.


Diccionario de la EDT

Explica cada paquete de trabajo

Puede incluir:

- descripción;
- responsable;
- criterios de aceptación;
- entradas;
- supuestos;
- riesgos.

## Formas de descomponer

## Funcional

Dividimos por funcionalidades.

```
Usuarios
Pagos
Reportes
Reservas
```

## Por casos de uso

Dividimos según interacciones completas entre usuario y sistema.

```
Registrar usuario
Reservar turno
Cancelar turno
Pagar reserva
```

## Por fases

```
Análisis
Diseño
Desarrollo
Pruebas
Deploy
```

También puede hacerse una estructura híbrida.

## DDD Domain Driven Design

Dividir el sistema segun el dominio del negocio

Por ejemplo un e-commerce:

```
Ventas
Pagos
Inventario
Envíos
```

### Core domain

Corazon del negocio -> la parte que diferencia al negocio

Ejemplo:

> Algoritmo propio de recomendaciones.
### Supporting domain

Es importante para el negocio pero no da ventaja competitiva 

Ejemplo:

> Catálogo.

### Generic Domain

Funcionalidad que puede resolverse con soluciones existentes 

Ejemplo:

> autenticación.


## Bounced Context

Frontera dentro del dominio

Donde un modelo y lengauje tienen un significado determinado

Ejemplo:

En:

**Ventas**

"Cliente" puede significar una cosa.

En:

**Soporte**

"Cliente" puede tener otra información.

No necesariamente queremos un único modelo gigante para todo el sistema.



## Lenguaje Ubicuo

Lenguaje comun que utilizan  desarrolladores, expertos del negocio , stakeholders 

Si el negocio dice:

> "Reserva"

el código debería intentar utilizar el mismo concepto.

Esto evita que:

> negocio diga una cosa y programación entienda otra.

## User Story mapping

Forma de organizar funcionalidades desde la perspectiva del usuario

Comprar producto
│
├── Buscar
├── Seleccionar
├── Agregar al carrito
├── Pagar
└── Recibir comprobante

## Story mapping 

Horizontal -> El viaje del usuario

	Buscar → Carrito → Pago → Confirmación

Vertical -> representa prioridad

Arriba:

> lo necesario para el MVP.

Abajo:

> funcionalidades posteriores.


## WBS vs Story Mapping vs DDD

| Técnica       | Se centra en                  |
| ------------- | ----------------------------- |
| WBS/EDT       | Trabajo del proyecto          |
| Story Mapping | Experiencia/flujo del usuario |
| DDD           | Dominio y negocio             |

## ADR 

Architecture Decision Record

Registro de una decision arquitectonica importante

Por ejemplo:

> "Decidimos usar Kafka para comunicación asíncrona."

¿Por qué lo registramos?

Porque dentro de seis meses alguien puede preguntar:

> "¿Por qué carajo usamos Kafka?"

Y en vez de responder:

> "Ni idea, estaba así cuando llegué."

tenemos un documento.

## Estructura de un ADR

### Contexto

¿Qué problema/situación teníamos?

### Decisión

¿Qué decidimos?

### Consecuencias

¿Qué efectos tiene?

Puede tener:

**Positivas**

- desacoplamiento;
- escalabilidad.

**Negativas**

- mayor complejidad;
- necesidad de monitoreo.