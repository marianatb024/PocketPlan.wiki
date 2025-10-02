# Aplicación del Algoritmo al Proyecto

###  Recordatorio del Primer Corte
En el primer corte identificamos la **problemática de la microeconomía personal en Bogotá**, donde muchas personas asalariadas enfrentan dificultades para manejar sus ingresos y gastos debido a:

- Falta de control en la planeación financiera mensual.  
- Incapacidad de cumplir metas de ahorro de forma constante.  
- Dificultad para identificar y reducir gastos innecesarios o “hormiga”.  
- Escasa planificación de inversiones que puedan mejorar su salud financiera a largo plazo.  

La solución planteada en esa etapa buscaba:  
1. **Distribuir de forma eficiente los ingresos mensuales.**  
2. **Asegurar el cumplimiento de una meta de ahorro.**  
3. **Identificar gastos innecesarios.**  
4. **Sugerir inversiones que ofrezcan mayor rendimiento.**  

---

###  Aplicación del algoritmo de Programación Dinámica (Mochila 0/1)
En el segundo corte, se decidió aplicar el **algoritmo de la mochila** mediante **programación dinámica** para modelar el proceso de toma de decisiones financieras.

#### Etapas de aplicación:
1. **Descontar primero el ahorro obligatorio y los gastos fijos.**  
   Esto asegura que la estabilidad económica de la persona no dependa de decisiones posteriores sobre gastos o inversiones.

2. **Modelar cada gasto variable o inversión como un ítem** con dos atributos clave:  
   - **Costo:** el monto de dinero que requiere.  
   - **Utilidad:** el beneficio que aporta (puede ser satisfacción personal, prioridad de necesidad o rendimiento esperado en el caso de inversiones).  

3. **Aplicar el algoritmo de la mochila**, que selecciona la combinación de ítems que:  
   - No supere el presupuesto disponible.  
   - Maximice la utilidad total para la persona.  

4. **Generar una salida final que muestre:**
   - Qué gastos fueron seleccionados.  
   - Cuánto dinero se gastó en total.  
   - Si la meta de ahorro se cumplió.  
   - La utilidad total alcanzada.  

---

###  Justificación de la elección
El algoritmo se escogió porque:  

- El problema de asignación de ingresos con restricciones es **análogo** al problema de la mochila.  
- A diferencia de un método voraz (*greedy*), que solo prioriza ítems en un orden específico, la **programación dinámica garantiza la mejor combinación posible** (óptima).  
- Permite adaptar las decisiones a **diferentes realidades socioeconómicas**:
  - En una familia de clase baja, se priorizarán gastos esenciales como mercado y transporte.  
  - En una persona de clase media, se incluirán gastos en educación y salud.  
  - En una persona de clase alta, se podrán incluir más inversiones o actividades de entretenimiento.  

Lo único que cambia son las **entradas del modelo** (ingreso, meta de ahorro, lista de gastos e inversiones). La lógica del algoritmo permanece igual.  

---

###  Ventajas de aplicar el algoritmo en PocketPlan
- **Flexibilidad:** se adapta a diferentes perfiles financieros.  
- **Eficiencia:** la complejidad O(n·W) es manejable en contextos reales (ya que los gastos no son miles, sino decenas).  
- **Objetividad:** elimina sesgos emocionales al momento de decidir en qué gastar.  
- **Escalabilidad:** se puede extender para manejar variantes de la mochila (acotada, ilimitada, multidimensional).  

---

###  Ejemplo de aplicación práctica
Supongamos una persona con:  
- **Ingreso mensual:** $3.000.000 COP  
- **Meta de ahorro:** $500.000 COP  
- **Gastos fijos:** $400.000 COP (arriendo) + $200.000 COP (servicios)  

**Presupuesto disponible para asignación:**  
$3.000.000 – $500.000 – $600.000 = $1.900.000  

**Opciones de gasto/inversión (ítems):**  
- Mercado: $900.000 – utilidad 90  
- Transporte: $400.000 – utilidad 60  
- Curso en línea: $600.000 – utilidad 85  
- Gimnasio: $200.000 – utilidad 40  
- Entretenimiento: $300.000 – utilidad 50  
- Inversión CDT: $800.000 – utilidad 100  

**Salida esperada con el algoritmo:**  
- Seleccionados: Mercado, Transporte, Curso en línea, Gimnasio  
- Total gastado: $2.100.000  
- Ahorro cumplido: $500.000  
- Utilidad total: 275  

Este resultado demuestra que el algoritmo toma decisiones óptimas: prioriza alimentación, transporte, educación y salud, y descarta entretenimiento o el CDT si no caben en el presupuesto.  

---

###  Conclusión
La aplicación del algoritmo de la mochila en **PocketPlan** permite que las personas no solo cumplan con sus **metas de ahorro**, sino que también logren un **mayor valor en la distribución de sus ingresos**.  

De esta forma, PocketPlan se convierte en una herramienta práctica de educación financiera que traduce un problema teórico de optimización en un **asistente digital para mejorar la vida real de los usuarios**.  
