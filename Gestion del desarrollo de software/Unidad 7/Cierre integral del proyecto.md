
**terminar de desarrollar el software no significa que el proyecto esté terminado**. 
Hay que realizar un cierre formal en tres dimensiones:

|Dimensión|¿Qué se hace?|¿Para qué?|
|---|---|---|
|**Técnico**|Congelar código, etiquetar versión, revocar accesos y transferir a mantenimiento.|Dejar el sistema estable, seguro y operativo.|
|**Administrativo**|Liquidar contratos, cerrar presupuestos y reasignar personal.|Finalizar los compromisos económicos y organizacionales.|
|**Documental**|Centralizar documentos, decisiones, cambios y registros.|Preservar el conocimiento y permitir auditorías futuras.|

### **Cierre técnico**

Se deja el software preparado para su mantenimiento:
- **Congelamiento:** impedir modificaciones no autorizadas en las ramas principales.
    
- **Versionado:** crear un Git Tag (ej. `v1.0.0`) que identifique la versión final.
    
- **Infraestructura:** eliminar servidores y servicios temporales que ya no se necesitan.
    
- **Credenciales:** revocar accesos temporales del equipo de desarrollo.
    
- **Handover:** transferir el sistema al equipo de mantenimiento, junto con accesos, monitoreo y Runbook (manual operativo).
    

### **2. Cierre administrativo**

Se finalizan los compromisos económicos y organizacionales:

- Liquidar contratos y suscripciones con proveedores.
    
- Comparar presupuesto planificado vs. costos reales.
    
- Cerrar órdenes de compra y registros contables.
    
- Reasignar los integrantes del equipo a otras áreas o proyectos.
    

### **3. Cierre documental**

Se conserva toda la información generada durante el proyecto:

- Centralizar documentación en un repositorio institucional.
    
- Archivar planes, riesgos, cambios aprobados y actas.
    
- Mantener trazabilidad de las decisiones (ADR) y cambios (CCB).
    
- Conservar evidencias para auditorías y futuras estimaciones

## **Para memorizarlo para el examen**

- **Técnico =** dejar el software funcionando y transferirlo a mantenimiento.
    
- **Administrativo =** cerrar la plata, los contratos y los recursos.
    
- **Documental =** guardar toda la información y el conocimiento del proyecto.