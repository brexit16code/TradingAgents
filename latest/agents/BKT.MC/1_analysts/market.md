**Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: Mantener posición actual en BKT.MC dada la valoración contenida, rendimiento por dividendo atractivo y prudencia ante la volatilidad reciente del sector bancario europeo, a la espera de una ruptura técnica de soportes y resistencias clave.

---

### Informe de Análisis Técnico y Fundamental: Bankinter, S.A. (`BKT.MC`)

#### 1. Contexto de Mercado y Datos Fundamentales
A fecha de 29 de noviembre de 2026, el valor analizado es **Bankinter, S.A. (`BKT.MC`)**, entidad cotizada en la Bolsa de Madrid (MCE) perteneciente al sector financiero (Bancos Regionales). 
* **Precio de Cierre (27/11/2026):** 13,96 EUR (`technical.close`)
* **Capitalización de Mercado:** 12.545.800.192 EUR (`fundamentals.marketCap`)
* **PER (Trailing):** 10,92 / **PER (Forward):** 9,61 (`fundamentals.trailingPE`, `fundamentals.forwardPE`)
* **Precio sobre Valor en Libros (P/B):** 1,87 (`fundamentals.priceToBook`)
* **Rentabilidad por Dividendo (Dividend Yield):** ~4,42% (`fundamentals.dividendYield`), con un *payout ratio* de 48,64% (`fundamentals.payoutRatio`).
* **Consenso de Analistas (Precio Objetivo Medio):** 16,705 EUR, con un rango entre 10,30 EUR y 22,50 EUR (22 opiniones de analistas, `fundamentals.targetMeanPrice`, `fundamentals.targetLowPrice`, `fundamentals.targetHighPrice`). Esto arroja un potencial alcista de consenso (*consensus upside*) del 19,66%.

#### 2. Análisis Financiero y de Resultados
De acuerdo con los estados financieros suministrados:
* **Ingresos Totales (Total Revenue):** Evolución positiva ascendiendo desde 2.913,7M EUR en 2023 hasta 3.082,4M EUR en 2024 y 3.128,4M EUR al cierre de 2025 (`statements` de ingresos).
* **Beneficio Neto (Net Income):** Crecimiento sostenido desde 844,8M EUR (2023) a 952,9M EUR (2024) y 1.089,9M EUR en 2025 (`statements` de ingresos).
* **Rentabilidad sobre Recursos Propios (ROE):** 17,64% (`fundamentals.returnOnEquity`), lo que refleja una excelente eficiencia operativa y rentabilidad sobre el capital propio en comparación con la media histórica del sector bancario regional.
* **Flujo de Caja:** Se observa un flujo de caja operativo negativo al cierre de 2025 (-598,8M EUR) y un flujo de caja libre negativo (-766,6M EUR) (`statements` de cashflow), lo cual es común en la dinámica contable y de balance de grandes entidades financieras, donde las variaciones en activos y pasivos de operación difieren de las empresas industriales. *Nota metodológica:* No se aplican reglas de deuda industrial/EBITDA ni PER industrial, dada su clasificación como entidad bancaria.

#### 3. Análisis Técnico y Dinámica de Precios
* **Tendencia y Medias Móviles:** El precio de cierre más reciente se sitúa en 13,96 EUR, por debajo de sus principales medias móviles de referencia: la SMA de 20 sesiones (14,26 EUR), la SMA de 50 sesiones (14,93 EUR) y la SMA de 200 sesiones (14,80 EUR). Esto indica una fase correctiva a medio plazo o consolidación lateral bajista.
* **Osciladores de Momento:** 
  * **RSI (14):** Se encuentra en 43,33 (`technical.rsi14`), reflejando una zona neutral con ligera inclinación bajista, lejos de condiciones de sobrecompra o sobreventa extrema.
  * **MACD:** Muestra valores negativos (`technical.macd`: -0,315; `technical.macd_signal`: -0,286), confirmando el sesgo bajista a corto plazo derivado del retroceso desde los máximos previos.
* **Volatilidad y Drawdown:** La volatilidad anualizada se sitúa en el 28,28% (`technical.volatility_pct`), mientras que el *drawdown* actual alcanza el -17,66% desde los máximos del periodo (`technical.drawdown_pct`).

#### 4. Contexto Macroeconómico Reciente (Titulares de Referencia)
Las bolsas europeas han mostrado un tono de rebote generalizado a finales de noviembre de 2026 (impulsadas por tecnología y banca, con subidas semanales notables en el IBEX 35, que cerró en 19.386 puntos el 27 de noviembre de 2026, +1,72%), a pesar de la preocupación por la inflación en España (IPC de noviembre de 2026 bajando al 4,1%) y las tensiones en torno al empleo en EE. UU. y la vivienda (fuentes: [Rankia](https://news.google.com/rss/articles/CBMikgFBVV95cUxPZ0EzUzJRbjZTS3lLQWladlBEcHo5UmpQaUV1YnkxRU94UjVFVU5XRFFSWklXNHhHODJ4aVQwNUViTTlLeTdVWVlEbTdCN1kzUmZWaEN5VEJxTy02akhlT041M2dycnRsZWpuUmljSDU0cHBGV3NacGZPZWROWm5HNkZKZ1NZdFZvb2NOSTNNT3o3Zw?oc=5), [Revista Consejeros](https://news.google.com/rss/articles/CBMiswFBVV95cUxPeWVOQ0s2YndkWDZKOVNkc2JxQVpEeTI1anNES3NfRnJmYTlaMHQwT0dEZTlWbFl0VnBwWjRhZnI4T09hdkZfZUV0ZmFRSm5GUFdYZ1A1ZW80TWctZ0NfcEM1c3ZHY3dNYTBRTFc0cmlMUG9ySHVOZXlpdDFpMEZhY1ZsVzhoRzZFUjhPd195OE9FMTdRcXFsMWh3aHdpVy1aU0dxNktISUphTTNpLVU1Z1V5OA?oc=5)).

#### 5. Selección Óptima de Indicadores Complementarios
Siguiendo los criterios metodológicos de selección de indicadores sin redundancias para supervisar la evolución de `BKT.MC`:
1. `close_50_sma`: Para identificar la dirección de tendencia a medio plazo y actuar como resistencia dinámica.
2. `close_200_sma`: Como referencia estructural de largo plazo.
3. `close_10_ema`: Para capturar giros rápidos de impulso a corto plazo.
4. `macd`: Para evaluar divergencias y cruces de impulso principal.
5. `macds`: Como línea de señal para filtrar entradas basadas en el MACD.
6. `rsi`: Para medir condiciones de sobrecompra/sobreventa en los impulsos de rebote.
7. `atr`: Para medir la volatilidad actual (`28.28%`) y dimensionar adecuadamente la gestión de riesgo y stops.
8. `boll`: Banda media de Bollinger (SMA de 20) combinada con bandas de desviación para vigilar potenciales rupturas de rangos de volatilidad.