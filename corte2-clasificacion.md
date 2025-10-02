# Clasificación y Comparación del Algoritmo

### Clasificación
- Tipo de problema: Optimización combinatoria  
- Técnica usada: Programación dinámica  
- Versión: Mochila 0/1 (cada ítem se toma o no se toma)

### Comparación con otros enfoques
- **Voraz:** rápido, pero solo sirve si se pueden fraccionar decisiones.  
- **Fuerza bruta:** garantiza solución, pero ineficiente al probar todas las combinaciones.  
- **Divide y vencerás:** no es ideal aquí, ya que no guarda subresultados intermedios.  
- **Programación dinámica:** óptima, eficiente y adaptable.

### Complejidad
- Tiempo: O(n·W)  
- Espacio: O(n·W), optimizable a O(W)  

### Variantes
- 0/1 (básico)  
- Acotada (limitada cantidad por ítem)  
- Ilimitada (repetición ilimitada)  
- Multidimensional (más de una restricción, como dinero + tiempo)  
