# ley-de-hubble-sdss
determinación de la constante de hubble mediante datos obtenidos de la base de datos del SDSS 
## Metodología
* **Limpieza de datos:** Filtrado de galaxias con $z > 0$ y error de medición `zErr < 0.001`.
* **Universo cercano:** Corte en $z < 0.15$ para aislar la muestra principal en el régimen lineal.
* **Cálculo de distancia:** Módulo de distancia usando la banda roja (`modelMag_r`) asumiendo una magnitud absoluta promedio $M = -21.0$, con filtro de *outliers* en $d < 800\text{ Mpc}$.
* **Ajuste:** Regresión lineal por mínimos cuadrados forzada al origen ($v = H_0 \cdot d$).

## Resultado principal
Se obtuvo una tasa de expansión estimada de **$H_0 = 61.28\text{ km/s/Mpc}$**, consistente con el orden de magnitud del valor cosmológico aceptado actualmente.

## Archivos incluidos
* `D1.csv`: Muestra de 10,000 galaxias obtenida del catálogo SDSS.
* Código fuente en Python (`pandas`, `numpy`, `matplotlib`, `seaborn`
