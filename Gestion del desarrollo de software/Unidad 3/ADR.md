Architecture decision records

Cada vez que tomemos una decision importante en nuestro equipo, un conceso sobre como hacer las cosas, sobre como tener la arquitectura de nuestro proyecto, si usamos cierta metodologia o desarrollo.
Lo anotamos en un documento que nos explique que decisiones hemos tomado el contexto que los rodea y como tenemos que hacer las cosas.

Donde tiene 

- **ID** : Identificador único (ADR-001, ADR-002...).
- **Título** : Nombre breve de la decisión.
- **Fecha**: Fecha en la que se tomó.
- **Estado**:  Propuesto, Aceptado, Rechazado, Reemplazado o Deprecated.
- **Contexto** :  Problema, necesidad o situación que motiva la decisión.
- **Decisión**:  Acuerdo al que llegó el equipo y qué se va a implementar.
- **Consecuencias** :  Ventajas, desventajas, limitaciones e impacto de la decisión.
Plantilla de Architectural Decision Record (ADR)
La siguiente es una plantilla de Architectural Decision Record (ADR) estandarizada y
comúnmente utilizada. Está diseñada para ser concisa y clara, basándose en el formato
MADR (Minimal Architectural Decision Record), que es muy popular por su sencillez y
eficacia. El formato MADR es un formato muy popular, pero existen varios distintos formatos
aceptados de ADR. Nosotros elegimos utilizar este por su simpleza y poca verbosidad.
1. Título
● ADR [Número]: [Título corto y descriptivo de la decisión (Ej: Uso de PostgreSQL
para persistencia de datos)]
○ Sugerencia: Numera secuencialmente (001, 002, 003...).
2. Estado
● Estado: [Propuesto / Aceptado / Rechazado / Obsoleto / Sustituido]
● Fecha: [Fecha en que se tomó la decisión / última actualización (YYYY-MM-DD)]
● Decisor/es: [Nombre/es o rol/es de quienes tomaron la decisión]
● Sustituye a (si aplica): [ADR Número y Título del ADR que esta decisión anula o
reemplaza]
3. Contexto
● Describe la situación o el problema que estamos tratando de resolver.
● Incluye las fuerzas en juego o los factores relevantes que llevan a la necesidad de
esta decisión.
○ Ej: Necesitamos una base de datos que maneje transacciones complejas,
sea altamente escalable en lectura y tenga un bajo costo de licenciamiento.
4. Alternativas Consideradas
● Enumera y describe brevemente las opciones principales que se evaluaron.
● Menciona los pros y contras clave de cada alternativa antes de elegir.
Alternativa Pro Contra
Opción A (Ej: MySQL) [Pro clave 1], [Pro clave
2]
[Contra clave 1], [Contra clave
2]
Opción B (Ej:
PostgreSQL)
[Pro clave 1], [Pro clave
2]
[Contra clave 1], [Contra clave
2]
Opción C (Ej: MongoDB) [Pro clave 1], [Pro clave
2]
[Contra clave 1], [Contra clave
2]
5. Decisión
● Declara la decisión final de forma clara y explícita.
○ Ej: Se elige PostgreSQL como el sistema de gestión de bases de datos
relacionales principal del proyecto.
6. Consecuencias
● Describe los impactos positivos (beneficios) y negativos (costos, riesgos,
requisitos de mantenimiento, cambios necesarios en otras partes) que resultan de la
decisión.
Impactos Positivos (Beneficios):
● [Beneficio 1: Ej: Aprovechamos la robustez del sistema de tipos y las características
avanzadas de transacciones.]
● [Beneficio 2: Ej: El coste de licenciamiento es nulo (Open Source).]
Impactos Negativos (Riesgos/Costos):
● [Riesgo/Costo 1: Ej: Se requiere entrenamiento adicional del equipo en el manejo de
comandos y optimización de PostgreSQL.]
● [Riesgo/Costo 2: Ej: La curva de aprendizaje inicial puede ser ligeramente más alta
que con MySQL.]