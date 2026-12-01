# ley-de-hubble-sdss
determinación de la constante de hubble mediante datos obtenidos de la base de datos del SDSS

---

## 1. Carga y limpieza de datos

Se cargó una muestra de 10,000 galaxias (`D1.csv`). Se filtraron únicamente registros con corrimiento al rojo positivo (z > 0) y bajo error espectroscópico (`zErr < 0.001`), calculando la velocidad de recesión mediante v = c \cdot z:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv('D1.csv', skiprows=1)
c = 299792.458  # Velocidad de la luz en km/s

df_proyecto = df[(df['z'] > 0) & (df['zErr'] < 0.001)].copy()
df_proyecto['velocidad_km_s'] = df_proyecto['z'] * c
```

---

## 2. Exploración espacial (Mapa del cielo)

Para verificar que la muestra proviene de distintas regiones del cielo y no de un solo punto aislado, se graficaron las coordenadas celestes (Ascensión Recta vs. Declinación):

```python
sns.scatterplot(x=df['ra'], y=df['dec'], s=2, color='black', alpha=0.5)
plt.title('Mapa del Cielo Observado por SDSS')
plt.xlabel('Ascensión Recta (Grados)')
plt.ylabel('Declinación (Grados)')
plt.show()
```

---

## 3. Cálculo de distancia y ajuste de Hubble

Para aislar el universo cercano (régimen lineal) se aplicó el corte z < 0.15. La distancia se estimó con el módulo de distancia usando la magnitud aparente en banda roja (`modelMag_r`) y asumiendo una magnitud absoluta promedio M = -21.0:

d_{\text{Mpc}} = 10^{\frac{m - M - 25}{5}}

Posteriormente se descartaron *outliers* con d \ge 800\text{ Mpc} y se realizó una regresión lineal por mínimos cuadrados forzada al origen (v = H_0 \cdot d):

```python
# Filtrado de universo cercano y cálculo de distancia
df_hubble = df_proyecto[df_proyecto['z'] < 0.15].copy()
M_abs = -21.0
df_hubble['distancia_Mpc'] = 10 ** ((df_hubble['modelMag_r'] - M_abs - 25) / 5)
df_hubble = df_hubble[df_hubble['distancia_Mpc'] < 800]

# Ajuste lineal forzado al origen
d = df_hubble['distancia_Mpc']
v = df_hubble['velocidad_km_s']
H0 = np.sum(d * v) / np.sum(d ** 2)
print(f"Constante de Hubble (H0): {H0:.2f} km/s/Mpc")

# Diagrama de Hubble final
plt.figure(figsize=(10, 6))
sns.scatterplot(x=d, y=v, s=10, color='b', alpha=0.35)
x_linea = np.linspace(0, d.max(), 100)
plt.plot(x_linea, H0 * x_linea, color='crimson', linewidth=2.5)
plt.title('Diagrama de Hubble: Expansión del Universo')
plt.xlabel('Distancia Estimada (Mpc)')
plt.ylabel('Velocidad de Recesión (km/s)')
plt.grid(True, alpha=0.3)
plt.show()
```

---

## 4. Resultados y conclusiones

* **Tasa de expansión estimada:** H_0 = 61.28\text{ km/s/Mpc}.
* **Conclusión:** Los datos reales del SDSS confirman una relación lineal positiva entre la distancia y la velocidad de recesión de las galaxias. El valor obtenido se aproxima a un ~10% del rango cosmológico aceptado actualmente (67\text{–}73\text{ km/s/Mpc}), siendo la principal fuente de dispersión el supuesto de brillo intrínseco constante (M = -21.0).

## 5. Referencia

* Carroll, B. W., & Ostlie, D. A. (2017). *An Introduction to Modern Astrophysics* (2nd ed.). Cambridge University Press.
