### **1. Dependencias obligatorias (Hard Logic)**

No se pueden cambiar fácilmente

Son dependencias que existen por una necesidad técnica, física o legal.

**Ejemplo:** No podés ejecutar pruebas unitarias si todavía no compilaste el código.

Primero compilás → Después probás.

### **2. Dependencias discrecionales (Soft Logic)**

Se pueden modificar

Son órdenes que el equipo decide seguir por conveniencia o buenas prácticas.

**Ejemplo:** Decidimos desarrollar primero el módulo de autenticación y después el catálogo porque queremos tener la seguridad resuelta desde el principio.

Podríamos hacerlo al revés, pero preferimos ese orden.

### **3. Dependencias externas**

Dependen de alguien ajeno al equipo

Son actividades condicionadas por factores externos al proyecto.

**Ejemplo:** No podemos integrar Mercado Pago hasta que el proveedor nos entregue las credenciales necesarias.

Dependemos de un tercero.

### **4. Dependencias internas**

Dependen del propio equipo

Son relaciones entre actividades que controla el equipo del proyecto.

**Ejemplo:** El frontend necesita que el backend termine de desarrollar un endpoint para poder integrarlo.

Dependemos de nuestro propio equipo


|Tipo|Idea principal|
|---|---|
|Obligatoria|No hay otra forma lógica o técnicamente viable.|
|Discrecional|Elegimos ese orden por conveniencia.|
|Externa|Depende de alguien de afuera.|
|Interna|Depende de nuestro equipo.|