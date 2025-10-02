# Contexto: ¿Qué es su algoritmo?

### Nombre del algoritmo
**Programación Dinámica – Problema de la Mochila (Knapsack Problem)**

---

### Explicación teórica breve
El problema de la mochila consiste en seleccionar un subconjunto de elementos, cada uno con un **costo** y una **utilidad**, de forma que:

- La suma de los costos no supere un límite máximo (la “capacidad de la mochila”).  
- La suma de las utilidades sea la mayor posible.  

En el contexto del proyecto de **microeconomía personal**, este algoritmo permite decidir cómo distribuir un ingreso mensual entre **gastos variables e inversiones** después de cubrir **gastos fijos y ahorro obligatorio**.  

- **Capacidad de la mochila (W):** dinero disponible para distribuir.  
- **Ítems:** cada gasto variable o inversión, con un costo y una utilidad (beneficio, satisfacción o rendimiento).  
- **Objetivo:** encontrar la combinación óptima que maximice la utilidad sin superar el presupuesto, garantizando la meta de ahorro.  

---

### Complejidad temporal y espacial
- **Tiempo:** O(n·W), donde *n* es el número de gastos/inversiones y *W* el ingreso disponible (capacidad de la mochila).  
- **Espacio:** O(n·W) en la versión básica. Se puede optimizar a **O(W)** usando solo una dimensión en la tabla de programación dinámica.  

---

### Ejemplo dentro del proyecto
- **Ingreso mensual:** $3.000.000 COP  
- **Meta de ahorro:** $500.000 COP  
- **Capacidad disponible (mochila):** $2.500.000 COP  

**Gastos e inversiones considerados:**
1. Mercado mensual en supermercado – costo $900.000 – utilidad 90  
2. Transporte (TransMilenio + gasolina) – costo $400.000 – utilidad 60  
3. Plan de entretenimiento (cine, streaming, restaurantes) – costo $300.000 – utilidad 50  
4. Curso en línea de inglés (educación) – costo $600.000 – utilidad 85  
5. Inversión en CDT (ahorro/inversión bancaria) – costo $800.000 – utilidad 100  
6. Gimnasio (salud y bienestar) – costo $200.000 – utilidad 40  

---

### Salida esperada con el algoritmo
El algoritmo selecciona los gastos que maximizan utilidad sin superar los **$2.500.000** disponibles:  

- Mercado ($900.000, utilidad 90)  
- Transporte ($400.000, utilidad 60)  
- Curso en línea ($600.000, utilidad 85)  
- Gimnasio ($200.000, utilidad 40)  

**Resultados:**
- Total gastado: $2.100.000  
- Ahorro cumplido: $500.000  
- Utilidad total: 275  

---

### Justificación
El algoritmo de la mochila aplicado con programación dinámica:  

- **Cumple las restricciones:** no se sobrepasa el ingreso mensual y se asegura la meta de ahorro.  
- **Maximiza utilidad:** prioriza lo que genera más valor (alimentación, transporte, educación, salud).  
- **Toma decisiones óptimas:** descarta gastos menos prioritarios (ejemplo: entretenimiento o CDT en ese mes) si no caben en el presupuesto, garantizando estabilidad financiera.  
