# Implementación en Python – Corte 2

En esta sección se muestra cómo aplicar el algoritmo de la mochila (programación dinámica) en Python para la gestión del presupuesto en el proyecto **PocketPlan**.

---

### 📌 Código en Python
```python
def presupuesto_optimo(gastos, ingresos, meta_ahorro):
    """
    gastos: lista de tuplas (costo, utilidad)
    ingresos: ingreso mensual disponible
    meta_ahorro: cantidad mínima de ahorro obligatorio
    """

    # Capacidad de la mochila = ingresos - meta de ahorro
    W = ingresos - meta_ahorro
    n = len(gastos)

    # DP[i][w] = utilidad máxima con primeros i gastos y capacidad w
    DP = [[0] * (W + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        costo, utilidad = gastos[i - 1]
        for w in range(1, W + 1):
            if costo <= w:
                DP[i][w] = max(DP[i - 1][w], DP[i - 1][w - costo] + utilidad)
            else:
                DP[i][w] = DP[i - 1][w]

    return DP[n][W]


# Caso de prueba
ingresos = 1000
meta_ahorro = 200
gastos = [(300, 70), (150, 40), (500, 90), (100, 30)]
# Cada gasto: (costo, utilidad/satisfacción)

resultado = presupuesto_optimo(gastos, ingresos, meta_ahorro)
print("Utilidad máxima alcanzada:", resultado)
