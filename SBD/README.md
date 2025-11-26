# Proyecto: Matemática Discreta Aplicada a Logística  
### Asignatura: Sistemas de Big Data
### Entrega: Cuaderno Colab ejecutable (.ipynb)
### Autora: Sabrina Gabas Jiménez  

## Descripción del proyecto
Este proyecto aplica conceptos fundamentales de Matemática Discreta (conjuntos, relaciones, funciones, lógica proposicional y grafos) para modelar un caso sencillo de logística con centros de distribución, camiones, rutas y pedidos.

El trabajo consiste en desarrollar un cuaderno **Google Colab** que cargue un dataset base, lo amplíe con nueva información y resuelva paso a paso 6 tareas analíticas.  
El proyecto termina con la generación de un archivo CSV con el ranking final de pedidos priorizados.

---

## Contenido del cuaderno

### **0) Contexto y datasets**
- Se cargan los datos base proporcionados (centros, camiones, rutas, pedidos).
- Se añaden:
  - Centro **CD_Sureste**  
  - Camión **C5**  
  - Ruta **Ruta_SE**  
  - Pedido adicional **P007**
- Se verifican todas las estructuras para asegurar coherencia.

---

### **1) Conjuntos — pedidos por centro**
Se definen dos conjuntos:  
- **A**: pedidos asociados a CD_Centro  
- **B**: pedidos asociados a CD_Este  

Se calculan e interpretan:
- Unión  
- Intersección  
- Diferencias A–B y B–A  

Incluye explicación operativa sobre el significado de **A ∩ B**.

---

### **2) Relaciones — asignación camión–ruta**
Se construye la relación:
> (camión, ruta) válida ⇔ base del camión = origen de la ruta  

Se analiza si la relación es:
- Funcional  
- Inyectiva  
- Sobreyectiva respecto a las rutas  

Después se añade una segunda ruta desde la base de C2 y se reevalúan las propiedades.

---

### **3) Funciones — costo y tarifa**
Se definen dos funciones:
- **f(pedido)** → costo según peso y recargo por peligrosidad  
- **g(costo)** → tarifa en {A, B, C, D} según umbrales  

Se calcula la composición **h = g ∘ f** para todos los pedidos.  
Luego se modifica un parámetro (p. ej., recargo peligroso) y se analiza cómo cambian las tarifas.

---

### **4) Lógica — priorización de pedidos**
Se implementan reglas lógicas:

- **PRIORIDAD_ALTA**: (urgente OR peligroso) AND destino = CD_Centro  
- **DESCARTADOS**: peso < 5  

Se genera un **ranking sin duplicados**:
1. Prioridad alta  
2. Urgentes restantes  
3. Resto  

Se exporta el archivo:  
 **`priorizacion_logistica.csv`**

---

### **5) Grafos — red de transporte**
Utilizando NetworkX se construye un grafo donde:
- Nodos = centros logísticos  
- Aristas = rutas entre centros  

Se calcula:
- Centralidad de grado (antes/después de añadir nueva arista CD_Este–CD_Oeste)  
- Impacto de añadir CD_Sureste al grafo (opcional)

---

### **6) Conclusión**
Resumen final del análisis:  
- Qué aportan los conjuntos, relaciones y funciones  
- Cómo la lógica define prioridad operativa  
- Efecto estructural del grafo en la red de transporte  
- Utilidad general del método para toma de decisiones logísticas  

---

## Archivos generados
- **Cuaderno Colab (`.ipynb`)** con todo el código y explicaciones.  
- **priorizacion_logistica.csv** — ranking final de pedidos.  
- Este **README.md**.

---

## Ejecución
1. Abrir el cuaderno en Google Colab.  
2. Ejecutar todas las celdas en orden.  
3. Verificar que el CSV se genera correctamente.  

---

## ✔️ Requisitos cumplidos (según rúbrica)
- [x] Datasets ampliados correctamente  
- [x] Conjuntos y operaciones explicados  
- [x] Relación camión–ruta analizada rigurosamente  
- [x] Funciones f, g y composición h implementadas  
- [x] Lógica de priorización correcta sin duplicados  
- [x] Grafo creado y comparado antes/después  
- [x] CSV exportado  
- [x] Explicaciones claras y ordenadas  

---

