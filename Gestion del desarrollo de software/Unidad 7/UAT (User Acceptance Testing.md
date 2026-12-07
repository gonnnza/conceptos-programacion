son las pruebas finales que realizan los usuarios o representantes del negocio para comprobar que el sistema satisface sus necesidades antes de aceptar su entrega y ponerlo definitivamente en producción


### **¿Cómo funcionan?**

1. Se prepara un entorno de pruebas (_staging_) similar al de producción.
    
2. Los usuarios ejecutan operaciones reales o representativas de principio a fin (_end-to-end_).
    
3. Comprueban que los resultados sean los esperados.
    
4. Registran los defectos encontrados y los clasifican según su severidad.

### **Clasificación de defectos**

|Severidad|Significado|¿Qué implica?|
|---|---|---|
|**Crítico**|Rompe el flujo principal, corrompe datos o impide operar.|Bloquea la aceptación.|
|**Mayor**|Falla importante, pero existe una alternativa temporal (_workaround_).|Requiere corrección prioritaria antes de producción.|
|**Menor**|Problema estético, textual o superficial.|No impide la operación.|