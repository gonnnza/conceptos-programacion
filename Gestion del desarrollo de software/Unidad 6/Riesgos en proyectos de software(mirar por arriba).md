1. **Scope Creep (Desviación del alcance):** Incorporar funcionalidades o cambios informalmente y sin evaluar su impacto.

- **Impacto:** Más trabajo, pérdida de foco y retrasos.
    
- **Mitigación:** Formalizar cambios mediante CR, intercambiar historias de esfuerzo equivalente o guardar solicitudes para futuras versiones (_Parking Lot_).
    

2. **Retrasos del cronograma:** Estimaciones optimistas, dependencias bloqueadas o impedimentos inesperados.

- **Impacto:** Incumplimiento de fechas y reducción del tiempo de pruebas.
    
- **Mitigación:**
    
    - **Crashing:** Agregar recursos a tareas de la ruta crítica (considerando la Ley de Brooks).
        
    - **Fast-Tracking:** Paralelizar tareas que eran secuenciales (con riesgo de retrabajo).
        
    - Reducir funcionalidades de menor prioridad para asegurar el MVP.
        
    

3. **Cambios imprevistos de requisitos:** Nuevas necesidades, regulaciones o cambios del mercado.

- **Impacto:** Retrabajo y componentes que quedan obsoletos.
    
- **Mitigación:** Arquitectura modular y desacoplada (SOLID, Hexagonal) y validaciones frecuentes mediante Sprint Reviews.
    

4. **Fallas de comunicación y conflictos:** Falta de coordinación, transparencia o acuerdos entre integrantes.

- **Impacto:** Trabajo duplicado, incompatibilidades y mal clima laboral.
    
- **Mitigación:** Daily Standups para sincronizar avances e impedimentos y retrospectivas (_blameless_) para mejorar procesos sin buscar culpables.
    

5. **Deuda técnica:** Atajos de programación, falta de pruebas, documentación o refactorización.

- **Impacto:** Menor velocidad de desarrollo y más errores.
    
- **Mitigación:** Registrar tareas de refactorización en el Product Backlog, reservar 15-20% de capacidad para mantenimiento e implementar Quality Gates automatizados.