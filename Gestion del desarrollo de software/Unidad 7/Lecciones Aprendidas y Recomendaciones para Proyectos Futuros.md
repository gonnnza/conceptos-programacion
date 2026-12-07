Son conocimientos obtenidos de los éxitos y errores de un proyecto que se documentan para evitar repetir problemas y mejorar proyectos futuros.

El objetivo es que ese conocimiento no quede solamente en la memoria del equipo, sino que se convierta en un **Activo de los Procesos de la Organización (OPA)**.

### **Estructura de una lección aprendida**

1. **Contexto y suceso:** qué ocurrió, dónde y en qué circunstancias.
    
2. **Impacto y causa:** qué consecuencias tuvo y cuál fue la causa raíz.
    
3. **Directiva accionable:** qué hacer para evitar que vuelva a ocurrir o repetir una buena práctica.
    

### **Estructura formal**

Cada lección debe incluir:

- **Identificador y título:** código único y nombre descriptivo.
    
- **Categoría:** área involucrada (Base de Datos, Arquitectura, Testing, etc.).
    
- **Situación:** qué problema o éxito ocurrió.
    
- **Impacto:** consecuencias sobre tiempo, costo, alcance o calidad.
    
- **Causa raíz:** por qué ocurrió realmente.
    
- **Recomendación:** qué hacer en futuros proyectos.

### **Ejemplos**

|Lección|Problema|Recomendación|
|---|---|---|
|Integración|Frontend bloqueado por un backend incompleto.|Usar contratos API (OpenAPI) y mocks.|
|Base de datos|Cambios manuales provocaron inconsistencias.|Usar migraciones versionadas (Flyway/Liquibase).|
|Alcance|Cambios solicitados informalmente.|Registrar cambios mediante tickets y analizar su impacto.|
|Calidad|Errores detectados al final.|Incorporar pruebas y análisis estático durante el desarrollo.|


### **Incorporación a la organización**

Para que las lecciones realmente sirvan, deben incorporarse a los procesos organizacionales:

1. **Actualizar DoR y DoD:** agregar verificaciones para evitar errores conocidos.
    
2. **Mejorar estimaciones:** ajustar COCOMO y Puntos de Función según desviaciones reales de proyectos anteriores.
    
3. **Mantener un repositorio de conocimiento:** almacenar las lecciones en un catálogo consultable que los nuevos equipos deban revisar.