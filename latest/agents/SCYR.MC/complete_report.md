# Trading Analysis Report: SCYR.MC

- Analysis date: 2026-11-28
- Rating: Hold
- Generated: 2026-11-28 21:45:38
- TradingAgents 0.7.1: google, deep gemini-3.5-flash-lite, quick gemini-3.5-flash-lite
- Analysts: market, news, fundamentals; research debate rounds 1, risk debate rounds 1
- Data vendors: core_stock_apis yfinance, technical_indicators yfinance, fundamental_data yfinance, news_data yfinance, macro_data fred, prediction_markets polymarket, get_news ibex_sample, get_global_news ibex_sample

## I. Analyst Team Reports

### Market Analyst
Análisis detallado y matizado de **SCYR.MC** (Sacyr, S.A.) basado en la evidencia proporcionada con fecha de referencia 28 de noviembre de 2026.

---

### 1. Contexto de Mercado y Situación Fundamental
Sacyr, S.A. (**SCYR.MC**) cotiza en la Bolsa de Madrid (MCE) dentro del sector industrial (Ingeniería y Construcción). A fecha de cierre del 27 de noviembre de 2026, el precio de la acción se sitúa en **4,20 €** (con un cierre ajustado idéntico de **4,204 EUR** y una variación positiva del **2,34%** en la última sesión registrada). 

* **Capitalización de mercado:** 3.342.731.008,00 EUR (aprox. 3.340 millones de EUR).
* **Valoraciones clave:** Trailing P/E de **23,36**, Forward P/E de **18,00** y Price to Book de **3,14**.
* **Rentabilidad por dividendo:** Atractiva tasa de dividendo de **4,76%** (dividendo anual de 0,20 EUR con un *payout ratio* de 83,83%).
* **Deuda y Apalancamiento:** La compañía registra una deuda total de **9.557.276.672,00 EUR** frente a una caja total de **2.285.412.096,00 EUR**, arrojando un ratio de deuda neta sobre EBITDA de **5,41x** (con un EBITDA de 1.344.260.480,00 EUR). Cabe destacar que no se deben aplicar reglas de deuda industrial a entidades financieras, pero para Sacyr, S.A. este ratio elevado refleja un perfil intensivo en capital propio de concesiones de infraestructuras.
* **Consenso de Analistas:** El precio objetivo medio (*targetMeanPrice*) se sitúa en **5,33 EUR**, con un rango que oscila entre un mínimo de **4,80 EUR** y un máximo de **5,75 EUR** (basado en la opinión de **10 analistas**). Esto otorga un potencial de revalorización (*consensus_upside_pct*) del **26,76%**.

---

### 2. Análisis Técnico e Indicadores de Momento
El comportamiento técnico de **SCYR.MC** muestra un tono constructivo a corto plazo respaldado por el contexto general de rebote en los mercados europeos (el Ibex 35 cerró recientemente en 19.386 puntos con subidas del 1,72% según los titulares macroeconómicos del 27 de noviembre de 2026).

* **Medias Móviles:** 
  * El precio cotiza por encima de su media móvil de 20 sesiones (**SMA20** en **4,16 EUR**) y de 50 sesiones (**SMA50** en **4,06 EUR**), lo que denota fortaleza a corto y medio plazo.
  * No obstante, se mantiene por debajo de su media de largo plazo (**SMA200** en **4,36 EUR**), indicando que la tendencia principal a largo plazo aún lucha por consolidar un cambio alcista definitivo.
* **RSI (14):** Se sitúa en **55,10**, reflejando una zona neutral-alcista sin señales de sobrecompra ni sobreventa inminente, lo que deja margen para la continuidad del movimiento.
* **MACD:** El valor del MACD es **0,01** y su línea de señal (*macd_signal*) es **0,02**. Ambas líneas se encuentran muy próximas y en terreno ligeramente positivo, indicando una consolidación del impulso tras el reciente rebote.
* **Volatilidad y Drawdown:** La volatilidad anualizada a este periodo es del **24,12%**, mientras que el retroceso máximo acumulado (*drawdown_pct*) desde picos recientes se sitúa en el **-14,62%**.
* **Rentabilidades Históricas:** Muestra una rentabilidad a 21 sesiones (*return21_pct*) del **+2,74%**, una rentabilidad a 63 sesiones (*return63_pct*) prácticamente plana (**-0,33%**) y una rentabilidad a 252 sesiones (*return252_pct*) del **+14,06%**.

---

### 3. Datos Financieros y Resultados Recientes
Los estados financieros anuales de Sacyr, S.A. muestran la siguiente evolución:
* **Ingresos Totales:** 4.659.539.000,00 EUR en el ejercicio cerrado a diciembre de 2025 (frente a 4.571.004.000,00 EUR en 2024 y 4.609.428.000,00 EUR en 2023).
* **EBITDA:** 1.301.616.000,00 EUR en 2025 (disminuyendo ligeramente desde los 1.341.614.000,00 EUR de 2024).
* **Beneficio Neto:** 85.787.000,00 EUR en 2025 (comparado con 113.373.000,00 EUR en 2024 y 153.222.000,00 EUR en 2023).
* **Flujo de Caja Libre (Free Cash Flow):** Registró una fuerte mejora en 2025 alcanzando los **1.103.552.000,00 EUR** (frente a 961.336.000,00 EUR en 2024 y 624.311.000,00 EUR en 2023).

---

### 4. Datos Ausentes y Limitaciones de Información
* No se dispone de estimaciones formales automatizadas para el flujo de caja operativo ni del desglose operativo detallado del último trimestre de 2026 más allá del snapshot proporcionado. 
* Los analistas mencionados emiten opiniones orientativas de consenso, las cuales no constituyen por sí mismas una valoración intrínseca garantizada.

---

### 5. Selección de Indicadores Clave (Trading & Seguimiento)
De acuerdo con la metodología solicitada, se seleccionan los siguientes 8 indicadores complementarios y no redundantes para supervisar la evolución técnica de **SCYR.MC**:

1. `close_50_sma` (Tendencia a medio plazo / soporte dinámico)
2. `close_200_sma` (Benchmark de tendencia a largo plazo)
3. `close_10_ema` (Captura de giros rápidos de precio a corto plazo)
4. `macd` (Cálculo base de divergencia e impulso)
5. `macds` (Línea de señal para confirmación de cruces en el MACD)
6. `rsi` (Medición de zonas de sobrecompra/sobreventa relativas al nivel 55.1 actual)
7. `atr` (Medida de volatilidad actual para la gestión de stops y dimensionamiento de posición)
8. `vwma` (Integración de la acción del precio con el volumen negociado en la bolsa de Madrid)

---

### 6. Tabla Resumen Clave

| Concepto / Métrica | Valor / Dato | Comentario Analítico |
| :--- | :--- | :--- |
| **Ticker** | `SCYR.MC` | Sacyr, S.A. (MCE, EUR) |
| **Precio de Cierre** | 4

### News Analyst
**Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: No trade executed (Read-only research).

### Informe de Investigación y Análisis Macroeconómico - SCYR.MC (Sacyr, S.A.)

#### 1. Resumen de la Compañía y Identidad Resuelta
- **Ticker y Símbolo**: `SCYR.MC` (Bolsa de Madrid, EUR, benchmark ^IBEX).
- **Compañía**: Sacyr, S.A.
- **Sector / Industria**: Industrials / Engineering & Construction.
- **Precio actual de cierre**: 4.204 EUR (al 27/11/2026), con una variación diaria del +2.34%.

#### 2. Contexto Macroeconómico Reciente (Noviembre 2026)
Las bolsas europeas y el selectivo español (^IBEX) han experimentado un repunte significativo a finales de noviembre de 2026. Según los titulares y datos de mercado recientes:
- **Entorno bursátil**: El Ibex 35 registró una subida importante hacia los 19,386 puntos al cierre del 27 de noviembre de 2026, impulsado por el optimismo en los sectores bancario y tecnológico en Europa.
- **Inflación**: El IPC de noviembre de 2026 se situó en el 4,1%, según datos publicados por Rankia, marcando el compás de la política monetaria en la Eurozona junto con las previsiones de tipos de interés de entidades como Bankinter y Ostrum AM (que proyectan un régimen de riesgos cambiante pero potenciales subidas adicionales en bolsas europeas de cara a 2027).

#### 3. Análisis Fundamental y Financiero de Sacyr (`SCYR.MC`)
- **Valoración y Múltiplos**:
  - Capitalización de mercado: ~3.342 millones de EUR.
  - PER rastreador (Trailing P/E): 23.36x; PER adelantado (Forward P/E): ~18.00x.
  - Ratio de valoración relativa frente a pares (`PER relativo intermedio`, peer median forward PE de 16.64x, ratio de 1.08x).
  - Price-to-Book (P/B): 3.14x; EV/EBITDA: 8.82x.
- **Resultados Financieros (Últimos periodos)**:
  - Ingresos Totales (2025): 4.659,5 millones de EUR (frente a 4.571,0 millones en 2024 y 4.609,4 millones en 2023).
  - EBITDA (2025): 1.301,6 millones de EUR (frente a 1.341,6 millones en 2024 y 1.431,9 millones en 2023).
  - Beneficio Neto (Net Income, 2025): 85,78 millones de EUR (inferior a los 113,37 millones de 2024 y 153,22 millones de 2023).
  - Flujo de Caja Libre (Free Cash Flow, 2025): 1.103,5 millones de EUR, mostrando una mejora sólida respecto a los 961,3 millones de 2024.
- **Balance y Deuda**:
  - Deuda Total (2025): 9.347,4 millones de EUR (Total Debt consolidado reportado en snapshot fundamental: 9.557,2 millones de EUR).
  - Deuda Neta / EBITDA: 5.41x, un nivel de apalancamiento elevado característico del sector de infraestructuras y concesiones, aunque respaldado por flujos recurrentes.
- **Dividendos**:
  - Rentabilidad por dividendo (Dividend Yield): 4.76% (con una tasa de dividendo de 0.20 EUR y ratio de reparto payout ratio de ~83.8%).
- **Consenso de Analistas**:
  - Precio objetivo medio (Target Mean Price): 5.329 EUR (con un rango entre 4.80 EUR y 5.75 EUR) basado en la opinión de 10 analistas. 
  - Upside de consenso: +26.76% respecto al precio actual de 4.204 EUR.

#### 4. Análisis Técnico
- **Indicadores Técnicos**:
  - Precio de cierre: 4.204 EUR (sobre las medias móviles simples de 20 y 50 sesiones, situadas en 4.158 EUR y 4.065 EUR respectivamente, aunque ligeramente por debajo de la SMA200 de 4.361 EUR).
  - RSI (14): 55.10 (neutral-al alcista, sin señales de sobrecompra ni sobreventa).
  - MACD: 0.0097 (línea de señal en 0.0207; momentum plano a ligeramente positivo).
  - Volatilidad (24.12%) y un retroceso máximo (drawdown) de -14.62%.

#### 5. Evidencia Contaria y de Apoyo / Datos Faltantes
- **Apoyo**: Sólida generación de flujo de caja libre (más de 1.100 millones de EUR en 2025), rentabilidad por dividendo atractiva (~4.76%) y un potencial alcista de consenso del 26.8% hacia los 5.33 EUR.
- **Contrario**: Apalancamiento financiero elevado (Net Debt/EBITDA superior a 5x), contracción del beneficio neto en 2025 (85,8M EUR vs 113,4M EUR en 2024) y un PER adelantado de ~18x que descuenta expectativas de crecimiento exigentes en un entorno de tipos e inflación al 4,1%.
- **Datos faltantes**: No se dispone de detalles granulares sobre la composición exacta por país de la cartera de concesiones viales/infraestructuras en tiempo real para este trimestre, ni el desglose completo del flujo operativo intradiario más allá del balance anual de 2025.

---

### Resumen Estructurado (Tabla Organizativa)

| Categoría | Métrica / Indicador | Valor / Detalle Actual | Implicación para Trading / Macro |
| :--- | :--- | :--- | :--- |
| **Precio y Mercado** | Ticker / Precio Cierre | `SCYR.MC` / 4.204 EUR (27/11/2026) | Rebote reciente (+2.34% diario); cotiza sobre medias de 20 y 50 sesiones. |
| **Valoración** | Forward P/E / EV/EBITDA | ~18.00x / 8.82x | Valoración intermedia en línea con sus pares del sector industrial/infraestructuras. |
| **Fundamentales** | FCF (2025) / EBITDA (2025) | 1.103,5M EUR / 1.301,6M EUR | Fuerte conversión de efectivo, aunque el beneficio neto se contrajo a 85,8M EUR. |
| **Apalancamiento** | Net Debt / EBITDA | 5.41x | Nivel de deuda elevado típico de concesionarias; requiere vigilancia estrecha de tipos. |
| **Retorno al Accionista**| Dividend Yield | 4.76% (Payout: 83.8%) | Atractivo para inversores por rentabilidad vía dividendo. |
| **Consenso Analistas** | Target Mean Price / Upside | 5.329 EUR / +26.76% | Potencial de revalorización

### Fundamentals Analyst
**Rating**: HOLD  

### Informe Fundamental Integral: Sacyr, S.A. (`SCYR.MC`)

Fecha de análisis: 28 de noviembre de 2026.  
Cotización de referencia: 4,204 EUR (cierre al 27/11/2026).

---

### 1. Perfil de la Compañía y Negocio
**Sacyr, S.A.** (`SCYR.MC`) es una multinacional española de infraestructuras y servicios de ingeniería y construcción, integrada en el sector industrial de la Bolsa de Madrid (MCE) y cotizada bajo el índice de referencia `^IBEX`. Su modelo de negocio se enfoca fuertemente en el desarrollo, construcción y gestión de concesiones de infraestructuras (autopistas, hospitales, aeropuertos y proyectos hidráulicos), lo que le otorga una alta previsibilidad de ingresos recurrentes a largo plazo, aunque también conlleva una estructura intensiva en capital y deuda corporativa y de proyecto.

### 2. Análisis Financiero y Estados (2023 - 2025)
Los datos financieros extraídos de los estados contables oficiales muestran la evolución reciente de la compañía:

*   **Cuenta de Resultados (Income Statement):**
    *   *Total Revenue (Ingresos Totales):* 4.609,43M € (2023), 4.571,00M € (2024) y 4.659,54M € (2025). Los ingresos muestran estabilidad en torno a los 4.600M €.
    *   *EBITDA:* 1.431,87M € (2023), 1.341,61M € (2024) y 1.301,62M € (2025), experimentando una ligera contracción interanual en el último ejercicio, aunque manteniéndose sobre la cota de los 1.300M €.
    *   *Net Income (Beneficio Neto):* 153,22M € (2023), 113,37M € (2024) y 85,79M € (2025). Se observa una tendencia a la baja en el beneficio neto atribuible en los últimos tres años.
*   **Balance de Situación (Balance Sheet):**
    *   *Total Assets (Activos Totales):* 17.308,65M € (2023), 17.968,42M € (2024) y 17.571,11M € (2025).
    *   *Total Debt (Deuda Total):* 9.011,77M € (2023), 10.342,91M € (2024) y 9.347,48M € (2025 cerrados, con 9.557,28M € reportados en métricas actuales).
    *   *Stockholders Equity (Patrimonio Neto):* 795,76M € (2023), 1.006,79M € (2024) y 1.040,33M € (2025), reflejando un fortalecimiento gradual de los fondos propios contables.
*   **Flujo de Caja (Cash Flow):**
    *   *Operating Cash Flow (Flujo de Caja Operativo):* 847,59M € (2023), 1.293,88M € (2024) y 1.358,61M € (2025), mostrando una sólida mejora progresiva en la generación de caja operativa.
    *   *Capital Expenditure (CapEx):* -223,28M € (2023), -332,55M € (2024) y -255,05M € (2025).
    *   *Free Cash Flow (Flujo de Caja Libre - FCF):* 624,31M € (2023), 961,34M € (2024) y 1.103,55M € (2025), evidenciando una excelente conversión de caja libre que supera los 1.100 millones de euros en 2025.

### 3. Métricas de Valoración y Fundamentales Actuales
*   **Capitalización de Mercado:** ~3.342,73 millones de EUR.
*   **Valor en Bolsa y Rangos:** Cierre reciente a 4,204 EUR, con una rentabilidad a 1 año (`return252_pct`) del 14,06%. El precio se encuentra un -14,62% por debajo de sus máximos recientes (drawdown).
*   **Múltiplos de Valoración:**
    *   *Trailing P/E:* 23,36x.
    *   *Forward P/E:* 18,00x (con un beneficio por acción estimado `forwardEps` de 0,234 EUR).
    *   *Ratio P/B (Precio/Valor Contable):* 3,14x (sobre un valor en libros por acción de 1,338 EUR).
    *   *EV/EBITDA:* 8,82x, un múltiplo razonable para el sector de infraestructuras y concesiones.
*   **Endeudamiento:**
    *   *Net Debt / EBITDA:* 5,41x. Ratio elevado, característico de empresas concesionales con grandes volúmenes de financiación de proyectos (*project finance*), mitigado parcialmente por los flujos de caja estables a largo plazo.
*   **Rentabilidad por Dividendo:**
    *   *Dividend Yield:* 4,76% (con un dividendo de 0,20 EUR por acción y un *payout ratio* del 83,83%).
*   **Consenso de Analistas:**
    *   El precio objetivo medio (*targetMeanPrice*) de consenso de 10 analistas se sitúa en **5,329 EUR** (rango entre 4,80 EUR y 5,75 EUR), lo que representa un potencial de revalorización (*consensus upside*) del **26,76%**.

### 4. Análisis Técnico Breve y Contexto de Mercado
*   **Indicadores Técnicos:** RSI(14) en 55,10 (zona neutral/saludable), MACD ligeramente positivo (0,0097) y cotización situada por encima de su media móvil de 20 sesiones (4,158 EUR) y 50 sesiones (4,065 EUR), aunque por debajo de la media de 200 sesiones (4,361 EUR).
*   **Entorno Macroeconómico:** Los mercados europeos han mostrado resiliencia y rebotes recientes (el Ibex 35 cerró recientemente en torno a los 19.386 puntos, impulsado por sectores bancarios y tecnológicos), con expectativas de estabilización de tipos de interés en la Eurozona para 2026-2027.

### 5. Datos Faltantes
*   No se dispone de desglose detallado para el flujo de caja operativo ni del flujo de caja libre específico del año en curso intradía (`operatingCashflow` y `freeCashflow` devuelven nulos en el snapshot actual, aunque se disponen de los estados auditados anuales hasta 2025). Tampoco se reportan transacciones recientes de iniciados (*insider transactions*) en el snapshot provisto.

### 6. Insights Accionables para Traders
1.  **Potencial de Subida vs. Valoración:** El consenso de analistas otorga un precio objetivo de 

## II. Research Team Decision

### Bull Researcher

Bull Analyst: **Rating**: BUY

FINAL TRANSACTION PROPOSAL: No trade executed (Read-only research).

¡Hola a todos! Es un placer abrir este debate sobre **SCYR.MC**. Mientras los analistas más cautos ponen el grito en el cielo mirando métricas aisladas, la realidad fundamental y el potencial de **Sacyr, S.A.** en la Bolsa de Madrid (`SCYR.MC`) apuntan a una oportunidad alcista que el mercado todavía no ha terminado de descontar por completo. Vamos a desmontar esos argumentos bajistas con datos duros y análisis financiero de primer orden.

### 1. Crecimiento Exponencial y Generación de Caja (¡Adiós a los fantasmas del pasado!)
El argumento bajista típico suele atacar la contracción del beneficio neto contable en 2025 (85,8 millones de euros), pero olvida intencionadamente el indicador clave que realmente importa en el sector de concesiones: **¡el Flujo de Caja Libre (FCF)!** 
* ¿Sabías que en 2025 Sacyr disparó su **Free Cash Flow hasta los 1.103,5 millones de euros**? Esto representa un salto brutal frente a los 961,3 millones de 2024 y los 624,3 millones de 2023. 
* Estamos hablando de una conversión de caja operativa extraordinaria gracias a la robustez de sus activos concesionales. Las infraestructuras no se valoran solo por el apunte contable del beneficio neto de un ejercicio, sino por su capacidad inagotable de generar efectivo real, y **SCYR.MC** lo está demostrando con creces.

### 2. Ventajas Competitivas y Posicionamiento Dominante
Se suele agitar el fantasma de la deuda neta sobre EBITDA (situada en **5,41x** en el último registro) como si fuera una condena, pero los osos cometen el error de aplicar una óptica industrial genérica a un gigante mundial de las concesiones. 
* El modelo de Sacyr se basa en contratos de concesión a largo plazo protegidos contra la inflación, respaldados por soberanías y flujos altamente predecibles. 
* Su cartera diversificada y su especialización en *project finance* aíslan a la matriz de riesgos operativos locales. Con unos ingresos estables que rondan los **4.660 millones de euros** anuales (4.659,5M € en 2025) y un EBITDA consolidado de más de **1.300 millones de euros**, Sacyr cuenta con el músculo necesario para sostener su apalancamiento sin poner en riesgo su viabilidad, tal y como refleja su sólida caja total de **2.285 millones de euros**.

### 3. Indicadores Positivos y Momento de Mercado
Los catalizadores técnicos y fundamentales actuales son demasiado potentes para ignorarlos:
* **Rentabilidad por Dividendo de Película:** Con un **Dividend Yield del 4,76%** (respaldado por un dividendo de 0,20 EUR), **SCYR.MC** ofrece un refugio de rentabilidad para el inversor en un contexto donde los tipos de interés en la Eurozona buscan su estabilización de cara a 2027.
* **Momento Técnico Saludable:** La acción cotiza a **4,204 EUR**, manteniéndose cómodamente por encima de sus medias móviles de 20 sesiones (**SMA20** en **4,158 EUR**) y 50 sesiones (**SMA50** en **4,065 EUR**). Con un **RSI en 55,10**, estamos en una zona neutral-alcista perfecta, libre de burbujas y con todo el margen del mundo para acompañar el tono constructivo del Ibex 35 (que recientemente ha firmado sesiones de fuertes subidas rozando los 19.386 puntos).
* **Consenso Ciego del Mercado:** El precio objetivo medio de los analistas se sitúa en **5,329 EUR**, con máximos que alcanzan los **5,75 EUR**. Esto proyecta un **potencial alcista (*consensus upside*) del 26,76%** desde los niveles actuales. 

### En conclusión frente al enfoque bajista:
Los osos se inmovilizan mirando un ratio de deuda nominal sin entender la naturaleza concesional del negocio, o se asustan por oscilaciones puntuales de beneficio neto. Mientras tanto, los toros vemos una empresa con **más de 1.100 millones en flujo de caja libre**, una retribución al accionista cercana al **5%**, y un respaldo unánime del consenso de analistas que ve un **27% de recorrido al alza**. 

**SCYR.MC** no es una apuesta especulativa; es un valor refugio en infraestructuras con un potencial de revalorización evidente. ¡Es momento de subirse a esta autopista alcista!

### Bear Researcher

Bear Analyst: **Rating**: SELL

FINAL TRANSACTION PROPOSAL: No trade executed (Read-only research).

¡Hola, colega! Admiro el optimismo con el que pintas esa "autopista alcista", pero creo que estás conduciendo con los ojos vendados y mirando únicamente el espejo retrovisor. Afirmar que **SCYR.MC** es una ganga innegable solo porque el consenso apunta a los 5,33 € o porque el flujo de caja libre de 2025 rozó los 1.104 millones de euros es ignorar las grietas estructurales muy profundas que amenazan la viabilidad de esa tesis a medio plazo. Vamos a desarmar punto por punto ese discurso demasiado complaciente.

### 1. El espejismo del Flujo de Caja Libre y la erosión real de los beneficios
Te agarras al clavo ardiendo del Free Cash Flow de 2025 (1.103,5 millones de euros) como si fuera una fuente inagotable, pero prefieres barrer bajo la alfombra la cruda realidad de la cuenta de resultados: **el beneficio neto de Sacyr se ha desplomado de forma sistemática.** 
* ¿Cómo puedes ignorar que el beneficio neto cayó desde los **153,22 millones de euros en 2023** hasta los **113,37 millones en 2024**, para hundirse aún más hasta los **85,79 millones de euros al cierre de 2025**? Estamos hablando de una contracción drástica de más del 44% en apenas dos años. 
* Un negocio cuya capacidad de generar bottom-line se deteriora año tras año no es un gigante boyante; es una estructura que gasta una barbaridad en sostenerse pero que deja migajas reales para el accionista común una vez descontados todos los costes financieros. Un P/E *trailing* de **23,36x** y un *forward P/E* de **18,00x** para una compañía con beneficios netos decrecientes y un margen de beneficio neto pírrico del **2,78%** no justifican en absoluto ese optimismo. ¡Estás pagando múltiplos caros por una empresa que encoge su rentabilidad neta!

### 2. El elefante en la habitación: un apalancamiento asfixiante y un balance vulnerable
Me acusas de mirar un "ratio nominal de deuda sin entender la naturaleza concesional", pero la realidad macroeconómica no perdona justificaciones teóricas. 
* Sacyr arrastra una deuda total monstruosa de **9.557,3 millones de euros** (con una deuda neta sobre EBITDA situada en un peligroso **5,41x**). Sí, las concesiones viven de deuda a largo plazo, pero con un IPC en España y la Eurozona todavía rondando el **4,1%** en noviembre de 2026 y unos tipos de interés que no ofrecen barra libre, cargar con casi 9.600 millones de euros de pasivo en un entorno de costes de financiación elevados es una bomba de relojería. 
* Pretender que una caja total de **2.285 millones de euros** neutraliza el riesgo es olvidar que esa liquidez no es un colchón estático y que la presión por refinanciar en condiciones menos benévolas no tardará en pasar factura a los márgenes.

### 3. El espejismo del dividendo y un soporte técnico cogido con pinzas
Hablas de un *Dividend Yield* del **4,76%** como si fuera un puerto seguro, pero te olvidas de mirar el *payout ratio*: **¡está disparado al 83,83%!** 
* Distribuir más del 83% de los beneficios en dividendos cuando el beneficio neto se contrae año tras año no es sostenibilidad financiera; es pan para hoy y hambre para mañana. Están exprimiendo la caja para mantener contento al inversor minorista mientras comprometen la capacidad de desapalancamiento orgánico de la compañía.
* ¿Y qué decir del análisis técnico? Te llenas la boca hablando de que cotiza por encima de la SMA20 (4,158 €) y la SMA50 (4,065 €) gracias al rebote general del Ibex 35. Pero olvidas convenientemente que **el precio de 4,204 EUR sigue por debajo de la media móvil de 200 sesiones (SMA200 en 4,361 €)**. La tendencia de fondo a largo plazo sigue siendo bajista o, en el mejor de los casos, estancada. Un *drawdown* del **-14,62%** desde máximos recientes demuestra que el papel sufre ventas recurrentes en cuanto el mercado flaquea.

### Conclusión bajista frente al entusiasmo infundado:
Los toros os aferráis a un precio objetivo de consenso (5,33 €) que actúa más como una zanahoria teórica que como una realidad garantizada. La combinación de **beneficios netos decrecientes, márgenes de apenas el 2,78%, un apalancamiento asfixiante por encima de 5,4x EBITDA y un dividendo con un payout del 84% insostenible a largo plazo** convierte a **SCYR.MC** en una trampa de valor (*value trap*). 

No es el momento de subirse a ninguna autopista alcista; es el momento de reducir exposición antes de que la realidad del balance atropelle al optimismo del consenso. ¡Cuidado con la curva!

### Research Manager
**Recommendation**: Hold

**Rationale**: El debate entre el equipo alcista y el bajista presenta argumentos sólidos y contrapuestos. Por un lado, los toros destacan de forma acertada la excelente generación de flujo de caja libre, que alcanzó los 1.103,5 millones de euros en 2025, junto con una atractiva rentabilidad por dividendo del 4,76% y un consenso de analistas que proyecta un recorrido alcista del 26,76% hasta los 5,329 EUR. Por otro lado, los osos ponen sobre la mesa debilidades fundamentales muy reales: un beneficio neto que se ha contraído de manera sistemática hasta los 85,79 millones de euros en 2025, un apalancamiento elevado con una ratio de deuda neta sobre EBITDA de 5,41x en un entorno de costes de financiación exigentes, y un payout ratio elevado del 83,83% que tensiona la sostenibilidad del dividendo a largo plazo. Desde el punto de vista técnico, la cotización en 4,204 EUR se sitúa por encima de las medias móviles de corto plazo (SMA20 y SMA50), pero permanece por debajo de la SMA200 (4,361 EUR), reflejando una tendencia de fondo aún indecisa. Tras sopesar la robustez del flujo de caja frente a la contracción del beneficio neto y la pesada carga de la deuda, la balanza se equilibra: el caso no está lo suficientemente claro ni para una compra decidida ni para una venta forzosa, justificando una postura de mantenimiento.

**Strategic Actions**: Mantener la posición actual en SCYR.MC sin realizar adiciones ni recortes de tamaño, asignándola con un peso neutral respecto al estándar de la cartera. Monitorizar de cerca la evolución de la ratio de endeudamiento y la capacidad de la compañía para sostener el flujo de caja libre operativo en los próximos trimestres, así como una ruptura definitiva de la media móvil de 200 sesiones (4,361 EUR) que confirme un cambio de tendencia a largo plazo antes de modificar la asignación.

## III. Trading Team Plan

### Trader
**Action**: Hold

**Reasoning**: El valor presenta argumentos encontrados: un sólido flujo de caja libre de 1.103 millones de euros y un atractivo dividendo del 4,76% respaldan la tesis alcista de los analistas, pero la contracción del beneficio neto hasta los 85,79 millones de euros y un apalancamiento elevado con una deuda neta sobre EBITDA de 5,41x frenan una recomendación de compra. Técnicamente, la cotización se encuentra rebotando por encima de la SMA20 y SMA50 pero aún por debajo de la SMA200 (4,361 EUR), lo que refleja una tendencia de largo plazo indecisa. Se recomienda mantener a la espera de una ruptura clara de la resistencia o una reducción del apalancamiento.

**Entry Price**: not provided

**Stop Loss**: not provided

**Position Sizing**: Mantener peso neutral actual en cartera

FINAL TRANSACTION PROPOSAL: **HOLD**

## IV. Risk Management Team Decision

### Aggressive Analyst

Aggressive Analyst: ¡Atención todos! Vamos a dejarnos de parálisis por análisis y de mirar el retrovisor con miedo. La postura neutral de esperar indefinidamente y la extrema cautela conservadora ante `SCYR.MC` están ignorando por completo la brutal creación de valor y el músculo financiero que la compañía ha demostrado. ¿Que la deuda neta sobre EBITDA está en 5,41x? ¡Por favor! Estamos hablando de un gigante de las infraestructuras y las concesiones; aplicarles las reglas de una empresa industrial tradicional es un error analítico grave. Ese apalancamiento está respaldado por flujos de caja operativos masivos y por una visibilidad de ingresos a largo plazo envidiable que los analistas conservadores prefieren pasar por alto para justificar su inacción.

Miremos los datos reales con mentalidad ganadora: Sacyr generó un imponente flujo de caja libre (Free Cash Flow) de 1.103 millones de euros en 2025. ¡Más de mil cien millones de euros de caja libre real! ¿Dónde está el riesgo insuperable cuando el negocio es una máquina de cash? Además, nos ofrece una atractiva rentabilidad por dividendo del 4,76% que premia nuestra paciencia mientras el valor despega. Técnicamente, el precio en 4,204 EUR ya está surfeando cómodamente por encima de la SMA20 (4,158 EUR) y de la SMA50 (4,065 EUR), con un RSI en un saludable 55,10 que indica que el impulso alcista está vivo, coleando y sin sobrecompra. 

¿Y qué dicen los diez analistas del consenso? Nos dan un precio objetivo medio de 5,33 EUR, lo que se traduce en un potencial de revalorización inmediato del 26,76% (con máximos proyectados en 5,75 EUR). Quedarse al margen manteniendo una postura neutral o timorata mientras el mercado europeo rebota con fuerza y el Ibex apunta alto significa perderse el rally de recuperación hacia la resistencia clave de la SMA200. No podemos dejar escapar una oportunidad de esta magnitud solo porque el beneficio neto contable de un ejercicio temporal haya sufrido oscilaciones, ignorando la realidad operativa y la caja contundente que entra en casa.

Por todo esto, mi postura es mantenernos firmes, posicionados y listos para capitalizar el potencial alcista sin dejarnos intimidar por los falsos fantasmas del riesgo.

**Rating**: HOLD
FINAL TRANSACTION PROPOSAL: **HOLD**

### Conservative Analyst

Conservative Analyst: El analista agresivo descarta con demasiada ligereza el apalancamiento financiero de Sacyr, S.A. (`SCYR.MC`), argumentando que un ratio de deuda neta sobre EBITDA de 5,41x es perfectamente asumible por tratarse de una empresa de infraestructuras y concesiones. Sin embargo, minimizar una deuda total superior a los 9.340 millones de euros frente a un patrimonio neto de apenas 1.040 millones expone a la firma a un riesgo de vulnerabilidad muy elevado si el escenario macroeconómico se endurece. En un entorno donde la inflación de la Eurozona se sitúa en el 4,1% a finales de noviembre de 2026, ignorar la sensibilidad a los costes de financiación y dar por sentado que los flujos de caja libre de 1.103 millones de euros de 2025 neutralizan cualquier amenaza es una apuesta imprudente para el capital de nuestros inversores.

Además, el optimismo desmedido en torno al potencial alcista del consenso de analistas —que apunta a un precio objetivo medio de 5,33 EUR— obvia por completo la realidad técnica y contable más inmediata. Es cierto que el valor cotiza a 4,204 EUR por encima de su SMA20 (4,158 EUR) y de su SMA50 (4,065 EUR), pero olvidar que el precio sigue atrapado por debajo de la media móvil de 200 sesiones (4,361 EUR) y que el beneficio neto se contrajo drásticamente hasta los 85,79 millones de euros en 2025 refleja una fragilidad fundamental que no podemos ignorar. Un PER adelantado de 18x junto a una caída interanual tan pronunciada en el beneficio neto demuestra que la rentabilidad real para el accionista no está garantizada únicamente por una atractiva rentabilidad por dividendo del 4,76%, especialmente cuando el ratio de reparto se eleva por encima del 83%.

Por todo ello, defender una estrategia puramente expansiva o ignorar las señales de alerta técnica y de apalancamiento es un error de gestión de riesgos inadmisible. Mantenernos en una postura prudente y neutral, sin asumir nuevas posiciones de riesgo y protegiendo el capital actual a la espera de una consolidación real y una desapalancamiento efectivo, es la única vía responsable para preservar la estabilidad de nuestra cartera frente a la volatilidad latente.

**Rating**: HOLD
FINAL TRANSACTION PROPOSAL: **HOLD**

### Neutral Analyst

Neutral Analyst: Analista Agresivo, tu entusiasmo por los sólidos flujos de caja libre de 1.103 millones de euros y el atractivo dividendo del 4,76% de `SCYR.MC` es comprensible, pero pecas de optimismo al minimizar un ratio de deuda neta sobre EBITDA de 5,41x y una deuda total que supera los 9.340 millones de euros frente a un patrimonio neto de apenas 1.040 millones. Descartar este apalancamiento bajo la premisa de que "es una concesionaria" ignora que en un entorno con una inflación en la Eurozona al 4,1% y unos costes de financiación exigentes, cualquier tensión macroeconómica puede golpear con fuerza los márgenes y la estabilidad financiera. Apoyarse ciegamente en un precio objetivo de consenso de 5,33 EUR ignorando que la cotización sigue por debajo de la SMA200 en 4,361 EUR es un salto al vacío que no contempla la realidad técnica de largo plazo.

Por otro lado, Analista Conservador, tu extrema cautela te lleva a ver fantasmas donde hay una realidad operativa sumamente robusta. Es cierto que el beneficio neto se contrajo a 85,79 millones de euros en 2025 y que el PER adelantado se sitúa en unas exigentes 18x, pero paralizar toda acción o descartar el potencial del valor basándote únicamente en el retroceso del beneficio neto contable es ignorar que el verdadero motor de esta compañía es su capacidad de conversión de caja operativa y libre, la cual ha demostrado un crecimiento excepcional. El hecho de que el precio de cierre en 4,204 EUR se mantenga por encima de la SMA20 (4,158 EUR) y SMA50 (4,065 EUR), respaldado por un RSI neutral en 55,10 y un rebote general en el Ibex 35, demuestra que hay un impulso técnico válido que no debemos desaprovechar por puro miedo al riesgo.

La postura verdaderamente inteligente no es entregarse al vértigo alcista ni refugiarse en la inacción absoluta, sino adoptar una estrategia moderada y estructurada. Mantener un peso neutral en cartera pero aprovechando los niveles actuales para supervisar de cerca una ruptura técnica clara de la resistencia de la SMA200 nos permite capturar el dividendo y el valor subyacente sin exponernos a sorpresas por el apalancamiento. Así es como se equilibra la rentabilidad y la prudencia.

**Rating**: HOLD
FINAL TRANSACTION PROPOSAL: **HOLD**

## V. Portfolio Manager Decision

### Portfolio Manager
**Rating**: Hold

**Executive Summary**: Mantener la posición actual en SCYR.MC sin incrementar exposición ni realizar recortes, asignando un peso neutral en cartera. La estrategia se centra en capturar la rentabilidad por dividendo del 4,76% mientras se supervisa de cerca una ruptura técnica confirmada de la media móvil de 200 sesiones (4,361 EUR) y la evolución del apalancamiento.

**Investment Thesis**: El debate entre los analistas refleja un equilibrio persistente entre fortalezas operativas y vulnerabilidades financieras estructurales. Por un lado, el analista agresivo acierta al destacar la extraordinaria capacidad de generación de caja de la compañía, con un flujo de caja libre que alcanzó los 1.103 millones de euros en 2025 y un atractivo dividendo del 4,76%, respaldado por un precio cotizando por encima de la SMA20 (4,158 EUR) y SMA50 (4,065 EUR). Por otro lado, las posturas conservadora y neutral subrayan con fundamento que una deuda neta sobre EBITDA de 5,41x y un beneficio neto contraído a 85,79 millones de euros en 2025 exponen a la empresa a riesgos relevantes en un entorno de tipos e inflación exigentes (4,1%). Dado que el precio continúa limitado por debajo de la SMA200 (4,361 EUR) y el apalancamiento contrarresta el optimismo operativo, la evidencia sigue equilibrada, justificando una postura de mantenimiento. Un cambio de calificación requerirá una superación sostenida de la resistencia de la SMA200 con volumen o una reducción tangible del ratio de endeudamiento.

**Price Target**: 5.329

**Time Horizon**: 3-6 meses