# Pseudocódigo / Implementación en Python

A continuación se presenta una implementación del plan financiero en Python, basado en la problemática y objetivos del proyecto.

```python
# ==============================
# Plan Financiero en Python
# ==============================

# Variables de entrada
ingreso = float(input("Ingrese su ingreso mensual: "))
ahorroMeta = float(input("Ingrese su meta de ahorro mensual: "))

# Gastos fijos
gastosFijos = []
n = int(input("¿Cuántos gastos fijos tiene? "))
for i in range(n):
    gastosFijos.append(float(input(f"Gasto fijo {i+1}: ")))

# Gastos variables
gastosVariables = []
m = int(input("¿Cuántos gastos variables tiene? "))
for i in range(m):
    gastosVariables.append(float(input(f"Gasto variable {i+1}: ")))

# Inversiones
inversiones = []
k = int(input("¿Cuántas inversiones tiene? "))
for i in range(k):
    monto = float(input(f"Monto de la inversión {i+1}: "))
    tasa = float(input(f"Tasa (%) de la inversión {i+1}: "))
    inversiones.append({"monto": monto, "tasa": tasa, "rendimiento": 0})

# ==============================
# Paso 1: Calcular presupuesto restante
# ==============================
presupuestoRestante = ingreso - ahorroMeta - sum(gastosFijos)

# ==============================
# Paso 2: Reducir gastos variables si exceden presupuesto
# ==============================
if sum(gastosVariables) > presupuestoRestante:
    gastosVariables.sort(reverse=True)  # ordenar de mayor a menor
    while sum(gastosVariables) > presupuestoRestante and gastosVariables:
        gastosVariables.pop(0)  # elimina el gasto más grande

# ==============================
# Paso 3: Analizar gastos pequeños (gasto hormiga)
# ==============================
umbralPequeno = 20  # se puede ajustar
gastosHormiga = [g for g in gastosVariables if g <= umbralPequeno]
if gastosHormiga:
    print("\nFrecuencia de gastos hormiga:", len(gastosHormiga))
    print("Total en gastos hormiga:", sum(gastosHormiga))

# ==============================
# Paso 4: Calcular rendimientos de inversiones
# ==============================
for inv in inversiones:
    inv["rendimiento"] = inv["monto"] * inv["tasa"] / 100

# Ordenar inversiones por rendimiento
inversiones.sort(key=lambda x: x["rendimiento"], reverse=True)

# ==============================
# Paso 5: Generar consejos personalizados
# ==============================
if sum(gastosHormiga) > 0.05 * ingreso:
    print(" Consejo: Tus gastos pequeños superan el 5% de tu ingreso, considera reducirlos.")

if ahorroMeta < 0.2 * ingreso:
    print(" Consejo: Intenta aumentar tu meta de ahorro al menos al 20% de tu ingreso.")

if inversiones and inversiones[0]["tasa"] < 3:
    print(" Consejo: Tus inversiones más rentables tienen baja tasa, busca alternativas con mayor rendimiento.")

if presupuestoRestante < 0:
    print("⚠ Consejo: Estás gastando más de lo que ingresas. Revisa tus gastos fijos y variables.")

# ==============================
# Paso 6: Salida final
# ==============================
print("\n--- Plan Financiero Final ---")
print("Meta de ahorro:", ahorroMeta)
print("Gastos fijos:", gastosFijos)
print("Gastos variables:", gastosVariables)
print("Inversiones (ordenadas por rendimiento):", inversiones)
print("Presupuesto restante:", presupuestoRestante)
yaml
Copy code
