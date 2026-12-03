Impact mapping
![[Pasted image 20261007191459.png]]

para que -> persona -> impacto -> que
Meta -> Actores -> Impacto/Como -> Cada cosa que se realiza

---
Moscow 
![[Pasted image 20261007192728.png]]

---
# COCOMO

COCOMO sirve para estimar principalmente:

> **esfuerzo + duración + cantidad de personas**

Acá ya no estamos midiendo “qué tan grande es el sistema”, sino intentando saber **cuánto trabajo va a llevar**.

COCOMO usa normalmente **KLOC**:

> KLOC = miles de líneas de código.

La fórmula básica del esfuerzo es:

**PM = A × (KLOC)^B**

Donde **PM** = personas-mes.

Después:

**TDEV = C × (PM)^D**

Eso nos da la **duración aproximada**.

Y:

**N = PM / TDEV**

Nos da la **cantidad promedio de personas**.

---
# 3. PERT

PERT aparece cuando **no estás seguro de cuánto va a durar una tarea**.

En vez de decir:

> “Esta tarea tarda 6 días”.

decís:

- **O = Optimista**
- **M = Más probable**
- **P = Pesimista**

Y calculás:

**E = (O + 4M + P) / 6**

---
Prueba de Concepto (POC ) -> Comprobar si algo funciona tecnicamente
Producto Minimo Viable -> Producto Minimo para satisfacer las necesidades del problema que se quiere abordar

Prototipo -> Representacion del producto para comprobar flujos y el diseño ux ui


---
**Supuesto = lo doy por cierto.**  
**Restricción = me limita.**  
**Dependencia = necesito que otra cosa ocurra/esté disponible.**

**EDT = Estructura de Desglose del Trabajo** (WBS en inglés).

Es una **descomposición jerárquica del trabajo de un proyecto**, dividiendo el proyecto grande en partes cada vez más pequeñas y manejables.

Ejemplo:

**Sistema de ventas**

- Backend
    - API de productos
    - API de usuarios
- Frontend
    - Pantalla de productos
    - Pantalla de usuarios
- Base de datos
    - Diseño
    - Implementación
- Testing

🧠 **Para el examen:**

> **EDT = dividir todo el trabajo del proyecto en partes más pequeñas y manejables.**

Y acordate de la **Regla del 100%**: esas partes deben representar **el 100% del trabajo del proyecto**.

Sí. Esto habla de **dos conceptos distintos**:

### 📦 Paquete de trabajo

Es la **unidad más pequeña de la EDT que podemos gestionar/controlar**.

Tiene que ser:

- **Estimable** → podemos calcular cuánto trabajo requiere.
    
- **Asignable** → podemos ponerle un responsable.
    
- **Auditable** → podemos comprobar si se hizo correctamente.
    
- Tiene un **entregable medible**.
    
- Tiene criterios de aceptación, insumos y supuestos.
    

Ejemplo:

**1.2 Backend**  
→ **1.2.1 Implementar login** ← paquete de trabajo

Podemos decir quién lo hace, cuánto tarda y qué significa que esté terminado.

🧠 **Memorizá:**

> **Paquete de trabajo = unidad de trabajo de la EDT que se puede estimar, asignar y controlar.**

---

### 🔒 Control de cambios

La **línea de base del alcance** es la versión del alcance que fue **aprobada**.

Si alguien quiere agregar algo importante:

❌ No se mete directamente al proyecto.

✅ Se analiza **qué impacto tiene** en tiempo, costo, recursos, alcance, etc., y pasa por el mecanismo de **gobernanza/CCB**.

🧠 **Memorizá:**

> **Cambio importante → analizar impacto → aprobar → incorporar.**

No es simplemente _“che, agreguemos esta feature”_.

Sí, **esa diferencia está perfecta**. Pensalo de mayor a menor:

- **Product Scope → ¿QUÉ se construye?**  
    Funcionalidades, APIs, características y atributos de calidad del producto.
- **Project Scope → ¿QUÉ TRABAJO hay que hacer para construirlo?**  
    Desarrollo, QA, CI/CD, infraestructura, gestión, etc.
- **Work Package → ¿CÓMO divido ese trabajo en unidades manejables?**  
    Una unidad discreta que se puede **estimar, asignar y auditar**.

La forma más fácil es preguntarte **qué hace el requisito**:

### 📥 EI — Entrada Externa

**Entra información al sistema** y eso provoca que el sistema procese/actualice algo.

> “Registrar usuario” → **EI**  
> “Crear producto” → **EI**  
> “Actualizar pedido” → **EI**

🧠 **EI = entra información.**

---

### 📤 EO — Salida Externa

El sistema **genera información hacia afuera**, normalmente con algún procesamiento.

> “Generar reporte de ventas” → **EO**  
> “Generar factura” → **EO**

🧠 **EO = sale información + procesamiento.**

---

### 🔎 EQ — Consulta Externa

El usuario **consulta información** y el sistema simplemente la recupera, **sin procesamiento significativo**.

> “Consultar producto por ID” → **EQ**  
> “Buscar cliente” → **EQ**

🧠 **EQ = preguntar/consultar.**

---

### 🗄️ ILF — Archivo Lógico Interno

Es un **grupo de datos que el propio sistema mantiene**.

> “Base de datos de usuarios” → **ILF**  
> “Base de datos de productos” → **ILF**

🧠 **ILF = datos que mi sistema guarda y mantiene.**

---

### 🌐 EIF — Archivo de Interfaz Externa

Son **datos que mi sistema utiliza pero que son mantenidos por otro sistema**.

> Mi sistema consulta datos de una API externa → **EIF**

🧠 **EIF = datos externos que mi sistema usa, pero no mantiene.**

### 🔥 Regla rápida

**¿Entra algo? → EI**  
**¿Sale un resultado procesado? → EO**  
**¿Solo consulto? → EQ**  
**¿Son datos que mi sistema mantiene? → ILF**  
**¿Son datos de otro sistema que yo uso? → EIF**

La distinción que más suele confundir es **EO vs EQ**:  
**EQ = consultar/mostrar datos**; **EO = generar una salida con procesamiento adicional**.

Tranqui, amigo. Vamos paso a paso y sin complicarla. Ya tenés casi todo el ejercicio hecho.

## Paso 1. ¿Qué tenemos?

De lo que calculamos antes:

- PFSA: 80
    
- FVA: 1,05
    
- PFA: 84
    
- Modo de desarrollo: Orgánico
    
- A = 2,4, B = 1,05, C = 2,5, D = 0,38
    

El problema es que COCOMO no usa directamente los PFA: necesita KSLOC, que representa miles de líneas de código.

## Paso 2. ¿Cómo conseguimos los KSLOC?

Necesitamos saber cuántas líneas de código se estiman por cada punto de función. Eso depende del lenguaje de programación.

Por ejemplo, supongamos que tu cátedra indica que se necesitan 50 líneas de código por cada PF:

LOC=84×50=4200LOC=84\times50=4200LOC=84×50=4200

Convertimos a miles:

KSLOC=42001000=4,2KSLOC=\frac{4200}{1000}=4{,}2KSLOC=10004200​=4,2

## Paso 3. Calculamos el esfuerzo

La fórmula es:

E=2,4×KSLOC1,05E=2{,}4\times KSLOC^{1{,}05}E=2,4×KSLOC1,05

Reemplazamos por 4,2:

E=2,4×4,21,05E=2{,}4\times4{,}2^{1{,}05}E=2,4×4,21,05

Eso nos da el esfuerzo estimado en persona-mes.

## Paso 4. Calculamos la duración

Con el esfuerzo obtenido, usamos:

TDEV=2,5×E0,38TDEV=2{,}5\times E^{0{,}38}TDEV=2,5×E0,38

El resultado es la duración estimada en meses.

Pero ojo: usé 50 líneas por PF solo como ejemplo. Para resolver tu ejercicio correctamente, necesito saber una cosa:

¿En tu consigna aparece una tabla de conversión de Puntos de Función a líneas de código (LOC) por lenguaje, o solamente te dieron los 84 PFA y los coeficientes de COCOMO?