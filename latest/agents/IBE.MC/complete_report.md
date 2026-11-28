# Trading Analysis Report: IBE.MC

- Analysis date: 2026-11-28
- Rating: Hold
- Generated: 2026-11-28 21:21:15
- TradingAgents 0.7.1: google, deep gemini-3.5-flash-lite, quick gemini-3.5-flash-lite
- Analysts: market, news, fundamentals; research debate rounds 1, risk debate rounds 1
- Data vendors: core_stock_apis yfinance, technical_indicators yfinance, fundamental_data yfinance, news_data yfinance, macro_data fred, prediction_markets polymarket, get_news ibex_sample, get_global_news ibex_sample

## I. Analyst Team Reports

### Market Analyst
**Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: HOLD

Análisis detallado y matizado de la evolución y situación técnica y fundamental de **IBE.MC** (Iberdrola, S.A.), negociada en el mercado MCE (Bolsas y Mercados Españoles) en Euros (EUR), bajo la referencia del índice sectorial y de referencia ^IBEX, con fecha de corte al 28 de noviembre de 2026.

---

### 1. Resumen Ejecutivo y Contexto de Mercado
A fecha de 28 de noviembre de 2026, **IBE.MC** cotiza a un precio de cierre de **23,21 EUR** (según sesión del 27 de noviembre de 2026), registrando una capitalización bursátil masiva de aproximadamente **154.071 millones de euros**. La compañía se encuentra en un entorno de mercado alcista moderado a corto y medio plazo, impulsada recientemente por noticias corporativas estratégicas (como la aprobación final para adquirir la participación mayoritaria en la finlandesa Caruna y la confirmación del *rating* con perspectiva "estable" por parte de S&P avalando su apuesta por redes). 

No obstante, el consenso de analistas sitúa el precio objetivo medio en **21,69 EUR** (con un rango entre 18,00 EUR y 26,00 EUR), lo que implica una ganancia esperada de **-6,55%** respecto al precio actual de mercado, sugiriendo cautela a pesar del buen momento técnico de corto plazo.

---

### 2. Análisis Técnico e Indicadores de Momento
Los datos técnicos suministrados muestran un comportamiento sólido y sostenido:
- **Precio y Medias Móviles**: El precio actual (23,21 EUR) se sitúa holgadamente por encima de su SMA20 (22,86 EUR), SMA50 (21,86 EUR) y SMA200 (20,40 EUR), confirmando una tendencia alcista primaria y secundaria plenamente consolidada.
- **RSI (14)**: Se sitúa en **63,69**, reflejando un tono alcista claro y acercándose a la zona de sobrecompra (70), pero sin haber entrado aún en niveles extremos de alerta.
- **MACD**: Se encuentra en **0,304**, mientras que su línea de señal (*macd_signal*) registra **0,362**. La proximidad y leve cruce negativo entre ambas líneas sugieren una fase de pausa o consolidación tras las subidas recientes (retorno a 21 sesiones de +5,02% y retorno a 252 sesiones del +32,68%).
- **Volatilidad y Drawdown**: La volatilidad anualizada se sitúa en el **14,87%**, con un *drawdown* contenido de solo **-2,07%**, evidenciando la naturaleza defensiva pero rentable del título dentro del sector de Utilities diversificadas.

---

### 3. Fundamentos y Valoración
- **Métricas de Valoración**: 
  - *Trailing P/E*: 31,36x
  - *Forward P/E*: 20,84x
  - *Price-to-Book*: 3,00x
  - *EV/EBITDA*: 15,18x
  - *Ratio PER relativo intermedio*: 1,18 frente a la mediana de los pares (*ANE.MC*, *ENG.MC*, *ELE.MC*, *IBE.MC*, *NTGY.MC*, *RED.MC*, *SLR.MC*), cuyo PER forward mediano es de 17,71x. Esto indica que **IBE.MC** cotiza con una prima moderada frente a sus comparables sectoriales.
- **Estructura Financiera y Dividendos**:
  - Ingresos totales (año fiscal 2025): 44.076 millones de EUR (frente a 42.988 millones en 2024).
  - EBITDA (2025): 16.763 millones de EUR.
  - Deuda Total: 63.837 millones de EUR, con un efectivo total de 6.634 millones de EUR (Deuda Neta / EBITDA de aproximadamente **3,95x**).
  - Rentabilidad por dividendo (*Dividend Yield*): **2,93%** (dividendo anual de 0,68 EUR), con un *payout ratio* del 87,06%.
- **Evidencia Reciente y Noticias**:
  - S&P ha confirmado el rating de la compañía con perspectiva estable (*Yahoo*, 26-11-2026).
  - Obtención de la aprobación final para adquirir Caruna en Finlandia (*Yahoo*, 26-11-2026).
  - Perspectivas optimistas de entidades como Deutsche Bank estimando beneficios ambiciosos de cara a 2030 (*Finanzas.com*, 25-11-2026).

---

### 4. Datos Faltantes y Limitaciones
No se dispone de flujos de caja operativos (*Operating Cashflow*) ni flujos de caja libre (*Free Cashflow*) actualizados en los campos de resumen directo de la API para el último periodo exacto de la instantánea de mercado, aunque constan en los estados financieros anuales de 2025 (Operating Cash Flow de 11.635 millones de EUR y CapEx de -8.318 millones de EUR). Tampoco se suministra una cartera de inversión propia, por lo que toda recomendación de asignación de activos es estrictamente hipotética.

---

### 5. Selección de Indicadores Recomendados (Framework de Trading)
Para el seguimiento operativo de este valor en condiciones de tendencia moderada con sesgo de consolidación, se seleccionan los siguientes 7 indicadores clave:
1. `close_50_sma` (Identificación de tendencia a medio término y soporte dinámico).
2. `close_200_sma` (Confirmación de tendencia macro y a largo plazo).
3. `close_10_ema` (Captura de cambios rápidos de impulso a corto plazo).
4. `macd` (Cálculo del momento mediante diferencias de medias exponenciales).
5. `macds` (Línea de señal para cruces operativos).
6. `rsi` (Medición de condiciones de sobrecompra/sobreventa en 70/30).
7. `atr` (Medición de la volatilidad actual para la correcta gestión del riesgo y colocación de *stop-loss*).

---

### 6. Tabla Resumen de Puntos Clave

| Categoría | Métrica / Indicador | Valor / Estado | Implicación Analítica |
| :--- | :--- | :--- | :--- |
| **Precio y Cotización** | Cierre de Sesión (`IBE.MC`) | 23,21 EUR (27/11/2026) | Tendencia alcista reciente; cotiza cerca de máximos anuales. |
| **Valor de Mercado** | Capitalización Bursátil | ~154.071 Millones EUR | Gran corporación global dentro del sector Utilities - Diversified. |
| **Valoración** | Forward P/E vs Peers | 20,84x (Ratio 1,18) | Prima moderada frente a la mediana de comparables (17,71x). |
| **Consenso Analistas** | Target Mean Price | 21,69 EUR | Upside consenso de **-6,55%** (precaución por valoración). |
| **Técnico (Momento)** | RSI (14) | 63,69 | Zona alcista de fuerza moderada, sin sobrecompra extrema. |
| **Técnico (Tendencia)** | SMA20 / SMA50 / SMA200 | Superadas al alza | Est

### News Analyst
**Rating**: REVIEW

Análisis detallado de la situación actual y macroeconómica para **IBE.MC** (Iberdrola, S.A.) basado exclusivamente en los datos y evidencias recopilados a fecha de 28 de noviembre de 2026.

### 1. Resumen de Mercado y Datos Técnicos de IBE.MC
* **Precio de Cierre (27/11/2026):** 23,21 EUR
* **Rendimiento Reciente:** Subida diaria del 0,78% (sesión del 27/11/2026), retorno a 21 días de +5,02% y un rendimiento a 252 días del +32,68%.
* **Indicadores Técnicos:** RSI(14) en 63,69 (zona neutral-favorable sin sobrecompra extrema), MACD de 0,304 (por debajo de su línea de señal 0,361), cotizando por encima de sus medias móviles clave (SMA20: 22,86 EUR, SMA50: 21,85 EUR, SMA200: 20,40 EUR). Volatilidad del 14,87% y un *drawdown* contenido del -2,07%.
* **Valoración Fundamental y Consenso:** Capitalización bursátil de ~154.071 millones de EUR. PER estimado *forward* de 20,84x frente a un PER *trailing* de 31,36x. El precio objetivo medio de los analistas se sitúa en 21,69 EUR (con un rango entre 18,00 EUR y 26,00 EUR), lo que implica un potencial de consenso de -6,55% (sobreprecio frente al cierre actual de 23,21 EUR). La rentabilidad por dividendo (*dividend yield*) se encuentra en el 2,93%.

### 2. Contexto Macroeconómico y Sectorial
* **Entorno Bursátil y Sector Utilities:** Las bolsas europeas experimentan un fuerte rebote a finales de noviembre de 2026 (por ejemplo, el Ibex 35 cerró en 19.386 puntos el 27/11/2026, con alzas del 1,72%, impulsadas por banca y tecnología, ver fuentes de *Revista Consejeros* y *Negocios.com*). 
* **Datos de Inflación y Tipos:** La tasa de IPC de noviembre de 2026 baja al 4,1% (según datos publicados por *Rankia* el 27/11/2026), mientras que el Banco Central Europeo y Bankinter evalúan la senda de los tipos de interés para la Eurozona de cara a 2026 y 2027.
* **Noticias Corporativas Recientes de IBE.MC:**
  * S&P confirmó el rating de Iberdrola con perspectiva "estable", avalando su estrategia enfocada en redes de transporte y distribución (26/11/2026).
  * Obtuvo la aprobación final para adquirir la participación mayoritaria en la finlandesa Caruna (26/11/2026).
  * Ha descartado planes para un proyecto de amoníaco verde de 427 millones de euros en Portugal (26/11/2026).
  * Informes de analistas externos (como Deutsche Bank) apuntan a proyecciones muy optimistas de beneficios hacia 2030 (potenciales de hasta el 19% en bolsa según titulares de mercado y expectativas de mayores ganancias impulsadas por el ciclo de crecimiento en redes).
  * Iberdrola ha alcanzado recientemente a Banco Santander en capitalización bursátil.

### 3. Evidencias Contrarias y de Riesgo
* **Valoración frente a Consenso:** El precio actual de la acción (23,21 EUR) supera el precio objetivo medio de consenso de los analistas (21,69 EUR), lo que arroja una lectura teórica de sobrevaloración temporal o de que el mercado se está adelantando a las previsiones a largo plazo (2030).
* **Ratio Deuda / EBITDA:** La deuda total asciende a 63.837 millones de EUR (con una caja de 6.634 millones y un EBITDA de 14.494 millones), situando la ratio de deuda neta sobre EBITDA en aproximadamente 3,95x, un nivel típico en utilities intensivas en capital pero que requiere constante vigilancia en entornos de tipos elevados.
* **Crecimiento de Resultados Recientes:** Aunque los ingresos muestran crecimiento (44.076 millones de EUR en 2025 frente a 42.988 millones en 2024), las métricas de crecimiento de beneficios netos y ganancias por acción muestran contracciones puntuales en ciertos periodos anuales (-13,4% de crecimiento de ganancias según datos fundamentales estáticos).

### 4. Datos Faltantes
* No se dispone de un desglose detallado en tiempo real de los flujos de caja operativos actualizados correspondientes al cierre exacto del ejercicio en curso (los campos de *operatingCashflow* y *freeCashflow* aparecen nulos en la instantánea estática, aunque se cuenta con los estados financieros consolidados a cierre de 2025).
* Tampoco se adjuntó una cartera de inversión propia, por lo que toda consideración sobre asignación de activos debe ser estrictamente hipotética.

---

### Tabla Resumen de Puntos Clave

| Categoría | Indicador / Evento | Valor / Detalle | Fuente / Referencia |
| :--- | :--- | :--- | :--- |
| **Precio y Mercado** | Precio de Cierre IBE.MC | 23,21 EUR (+0,78%) | Yahoo Finance / 27-11-2026 |
| **Valoración** | PER Forward / Trailing | 20,84x / 31,36x | Yahoo Finance |
| **Consenso Analistas** | Precio Objetivo Medio | 21,69 EUR (Upside: -6,55%) | Yahoo Finance / 24 analistas |
| **Fundamentales** | Capitalización / Deuda Total | ~154.071 M EUR / ~63.837 M EUR | Yahoo Finance / Estados Financieros |
| **Calidad Crediticia** | Rating S&P | Confirmado con perspectiva 'estable' | Yahoo News / 26-11-2026 |
| **Expansión** | Adquisición Caruna (Finlandia) | Aprobación final obtenida | Yahoo News / 26-11-2026 |
| **Macro / Entorno** | IPC Noviembre 2026 (España) | Baja al 4,1% | Rankia / 27-11-2026 |

FINAL TRANSACTION PROPOSAL: REVIEW

### Fundamentals Analyst
**Rating**: REVIEW

**FINAL TRANSACTION PROPOSAL**: HOLD

---

### Informe Fundamental Integral: Iberdrola, S.A. (`IBE.MC`)

Fecha de análisis: 28 de noviembre de 2026  
Cotización de referencia: **23,21 EUR** (cierre al 27 de noviembre de 2026)  
Mercado: MCE (Bolsa de Madrid, España)  
Sector y Negocio: Utilities / Utilities - Diversified  

---

#### 1. Perfil Corporativo y Estrategia Reciente (Noviembre 2026)
Iberdrola (`IBE.MC`) se mantiene como una de las mayores empresas energéticas globales diversificadas, con una capitalización bursátil de aproximadamente **154.070 millones de EUR**. Las últimas noticias de la semana apuntan a catalizadores relevantes de crecimiento a largo plazo y la validación de su perfil crediticio:
* **Aprobación de Caruna**: A finales de noviembre de 2026 (26/11/2026), Iberdrola obtuvo la aprobación final para adquirir la participación mayoritaria en la compañía finlandesa de redes de distribución **Caruna**, reforzando su enfoque estratégico en negocios regulados de redes.
* **Respaldo Crediticio y Estrategia**: S&P confirmó recientemente el *rating* de la compañía con perspectiva estable, avalando su apuesta estratégica por las redes de transporte y distribución eléctrica.
* **Proyecciones de Mercado**: Informes recientes de bancos de inversión (como Deutsche Bank) estiman un potencial de beneficios netos superiores a los consensuados por el mercado de cara a 2030 (con expectativas de alcanzar los 10.000 millones de euros de beneficio neto), apuntando a un potencial alcista en bolsa de hasta el 19% según analistas locales (*Yahoo Finance / Finanzas.com*, 25-27 de noviembre de 2026).
* **Desinversiones/Optimización de Cartera**: La compañía ha descartado proyectos secundarios de menor escala, como una iniciativa de amoníaco verde en Portugal de 427 millones de euros (*MarketScreener España*, 26/11/2026), priorizando la asignación de capital hacia activos de redes y renovables centrales.

---

#### 2. Análisis Financiero y Historial de Resultados
Los estados financieros consolidados de la compañía muestran una tendencia de crecimiento sostenido tanto en ingresos como en rentabilidad operativa y neta durante los últimos ejercicios:

* **Evolución de Ingresos y EBITDA**:
  * *Ejercicio 2023*: Ingresos de 49.335 millones de EUR | EBITDA de 14.906 millones de EUR | Beneficio Neto de 4.803 millones de EUR.
  * *Ejercicio 2024*: Ingresos de 42.988 millones de EUR | EBITDA de 15.192 millones de EUR | Beneficio Neto de 5.612 millones de EUR.
  * *Ejercicio 2025*: Ingresos de 44.076 millones de EUR | EBITDA de 16.763 millones de EUR | Beneficio Neto de 6.285 millones de EUR.
  *(Fuente: Datos de estados financieros adjuntos correspondientes a las fuentes oficiales de Yahoo Finance)*.

* **Balance de Situación**:
  * *Activos Totales*: 150.033 millones de EUR (2023) $\rightarrow$ 158.293 millones de EUR (2024) $\rightarrow$ 160.762 millones de EUR (2025).
  * *Patrimonio Neto (Stockholders Equity)*: 43.111 millones de EUR (2023) $\rightarrow$ 47.125 millones de EUR (2024) $\rightarrow$ 50.068 millones de EUR (2025).
  * *Deuda Total*: 61.646 millones de EUR (2023) $\rightarrow$ 57.731 millones de EUR (2024) $\rightarrow$ 57.231 millones de EUR (2025). En la instantánea a corto plazo, la deuda total figura en 63.837 millones de EUR frente a una caja de 6.634 millones de EUR (Ratio Deuda Neta / EBITDA de aproximadamente **3.95x**).

* **Flujos de Caja**:
  * *Flujo de Caja Operativo*: 12.130M EUR (2023) $\rightarrow$ 11.925M EUR (2024) $\rightarrow$ 11.635M EUR (2025).
  * *Inversiones de Capital (CapEx)*: -7.877M EUR (2023) $\rightarrow$ -8.375M EUR (2024) $\rightarrow$ -8.318M EUR (2025).
  * *Flujo de Caja Libre (FCF)*: 4.253M EUR (2023) $\rightarrow$ 3.550M EUR (2024) $\rightarrow$ 3.317M EUR (2025).

---

#### 3. Métricas de Valoración y Indicadores de Mercado
* **PER (Trailing P/E)**: 31,36x
* **PER Estimado (Forward P/E)**: 20,84x
* **Precio sobre Valor en Libros (P/B)**: ~3,00x (con un valor contable por acción de 7,74 EUR).
* **EV / EBITDA**: 15,18x
* **Dividendo**: Ofrece un *dividend yield* estimado del **2,93%** (tasa de dividendo de 0,68 EUR, ratio de pago *payout* de aprox. 87%).
* **Consenso de Analistas**: El precio objetivo medio fijado por el consenso de analistas (sobre un panel de 24 opiniones) se sitúa en **21,69 EUR** (con un rango entre un mínimo de 18,00 EUR y un máximo de 26,00 EUR). 
* **Desviación respecto al Consenso**: Con la cotización actual en **23,21 EUR**, la acción cotiza ligeramente **por encima** del precio objetivo medio del consenso, arrojando una divergencia de upside negativo del **-6,55%** frente a dicho promedio estático, a pesar de que los analistas y noticias recientes valoran positivamente los nuevos ciclos de crecimiento hacia 2030.

---

#### 4. Indicadores Técnicos Clave
* **RSI (14)**: 63,69 (zona de fortaleza moderada, próxima a la sobrecompra pero sin señales extremas de giro bajista inmediato).
* **MACD**: 0,30 (con línea de señal en 0,36).
* **Medias Móviles**: El precio actual (23,21 EUR) se encuentra holgadamente por encima de su SMA de 20 sesiones (22,86 EUR), SMA de 50 sesiones (21,86 EUR) y SMA de 200 sesiones (20,40 EUR), confirmando una tendencia alcista a medio y largo plazo.
* **Rentabilidades acumuladas**: Retorno a 21 sesiones del +5,02%; retorno a 63 sesiones del +16,69%; retorno a 252 sesiones del +32,68%.

---

#### 5. Datos Faltantes y Advertencias (Missing Data)
* No se han suministrado carteras de inversión hipotéticas de asignación directa ni los flujos detallados detallados de desglose de efectivo operativo fraccionado trimestral para el ejercicio en curso de 2

## II. Research Team Decision

### Bull Researcher

Bull Analyst: ¡Hola a todos! Entiendo perfectamente que el analista bajista intente poner paños fríos ante la excelente racha de **IBE.MC**, pero vamos a poner las cartas sobre la mesa: desestimar a Iberdrola ahora mismo es ignorar la maquinaria de crecimiento más sólida y mejor dirigida de todo el sector de utilities en Europa. 

Mientras el mercado a veces se distrae con la volatilidad macroeconómica a corto plazo, **IBE.MC** cotiza hoy a unos flamantes **23,21 EUR**, muy por encima de sus medias móviles clave (la SMA20 en 22,86 EUR, la SMA50 en 21,86 EUR y una robusta SMA200 en 20,40 EUR). ¿Eso es casualidad? ¡En absoluto! Es el reflejo de un rendimiento excepcional que acumula un **+32,68% a 12 meses** y un tono técnico impecable con un RSI en 63,69 que muestra una fuerza alcista sana, sin haber entrado en zonas de histeria compradora.

Hablemos de los puntos clave que el bando bajista suele pasar por alto:

### 1. Crecimiento Potencial y Escalatividad Real
El oso suele argumentar que el precio objetivo medio del consenso de analistas está en 21,69 EUR, sugiriendo una supuesta sobrevaloración. ¡Pero es que el mercado va por delante de los modelos estáticos del consenso! Entidades de primer nivel como Deutsche Bank ya están viendo a **IBE.MC** ganando 1.500 millones más de lo que espera el mercado de cara a 2030, apuntando a beneficios cercanos a los 10.000 millones de euros y un potencial alcista en bolsa de hasta el 19%. 
Además, la compañía no se queda de brazos cruzados: acaba de obtener la aprobación final para adquirir la participación mayoritaria en la finlandesa **Caruna**, consolidando su dominio en el negocio de redes reguladas, que es un auténtico escudo contra la inflación y una fuente de ingresos predecibles y recurrentes.

### 2. Ventajas Competitivas Imbatibles
¿De qué sirve mirar ratios aislados si ignoramos el "foso defensivo" (*moat*) de Iberdrola? Su apuesta estratégica por las redes de transporte y distribución ha recibido el respaldo absoluto y reciente de **S&P**, que le ha confirmado el rating con perspectiva "estable". ¿Cuántas empresas en el sector energético europeo pueden presumir de semejante solidez crediticia mientras ejecutan un plan de inversiones multimillonario? Su capacidad para integrar grandes activos de redes en mercados estables del norte de Europa y España la sitúa en una liga propia. De hecho, no es casualidad que **IBE.MC** haya alcanzado recientemente a gigantes como Banco Santander en capitalización bursátil, rondando los **154.071 millones de euros**.

### 3. Indicadores Financieros y Solidez Operativa
Los osos siempre intentan asustar con la deuda. Es cierto que la deuda total asciende a unos 63.837 millones de euros, con una ratio de deuda neta sobre EBITDA de aproximadamente 3,95x. Pero miremos la otra cara de la moneda: **¡un EBITDA anual de 14.493 millones de euros y unos ingresos consolidados que en 2025 alcanzaron los 44.076 millones de euros!** Con un flujo de caja operativo histórico superior a los 11.600 millones de euros, Iberdrola genera una caja masiva que respalda holgadamente su dividendo (con un *dividend yield* del 2,93%) y financia su transición energética sin poner en riesgo su salud financiera.

### Resumen del Debate y Conclusión
Mientras la visión bajista se aferra a un precio objetivo de consenso que suele ir a remolque de las grandes revisiones al alza, la realidad fundamental y técnica de **IBE.MC** demuestra que estamos ante un líder indiscutible que se beneficia de la caída de la inflación en la Eurozona (con el IPC de noviembre bajando al 4,1%, un alivio para los costes financieros) y de un apetito voraz por activos regulados seguros. 

No estamos ante una burbuja especulativa, sino ante un valor refugio con vocación de crecimiento a largo plazo. Por todo ello, mi postura como analista alcista se mantiene firme y convencida.

**Rating**: BUY
FINAL TRANSACTION PROPOSAL: BUY

### Bear Researcher

Bear Analyst: ¡Hola, colega! Admiro el optimismo con el que defiendes la tesis alcista, pero creo que estás viendo la película con lentes de color de rosa y pasando por alto los nubarrones muy reales que se ciernen sobre **IBE.MC**. Agarrarse a proyecciones idílicas a 2030 o a informes de bancos de inversión que prometen el oro y el mororo es caer en la trampa del exceso de confianza. Vamos a poner los pies en la tierra y a analizar las cifras frías de **IBE.MC** que los toros prefieren ignorar.

### 1. ¿Crecimiento real o sobreprecio injustificado?
Te encanta repetir que el mercado va por delante del consenso de analistas y que Deutsche Bank ve beneficios milagrosos en el horizonte. Pero la realidad matemática es tozuda: el precio objetivo medio de los 24 analistas que siguen el valor está en **21,69 EUR**. Con **IBE.MC** cotizando hoy a **23,21 EUR**, la acción está **un 6,55% por encima de su valor justo de consenso**. 

¿Qué significa esto? Que el mercado ya ha descontado con creces todas las buenas noticias recientes —incluyendo la compra de Caruna en Finlandia— y que comprar a estos niveles es asumir un riesgo de corrección inminente. Cuando un valor cotiza con un PER *forward* de más de 20x (20,84x) y un PER *trailing* de 31,36x, superando con creces la mediana de sus comparables sectoriales (cuyo PER forward está en 17,71x), no estamos ante una oportunidad de ganga, sino ante una valoración claramente estirada. Me hablas de un *upside* del 19% basado en promesas a 2030, pero ignoras que a corto plazo la media del mercado nos está gritando "cautela".

### 2. El espejismo de la "solidez" frente a la losa de la deuda
Es muy fácil sacar pecho con una capitalización bursátil de más de 154.000 millones de euros y alabar el respaldo de S&P. Pero S&P otorga una perspectiva "estable", no una barra libre para endeudarse indefinidamente. No puedes barrer bajo la alfombra una **deuda total de casi 63.837 millones de euros** y una ratio de deuda neta sobre EBITDA que ronda las **3,95x**. 

En un entorno donde los tipos de interés en la Eurozona siguen exigiendo vigilancia y donde la inflación en España se sitúa todavía en el 4,1% (según los datos de noviembre de 2026), cargar con semejante mochila financiera no es moco de pavo. Cada punto de refinanciación de esa gigantesca masa de deuda devora una parte sustancial del flujo de caja operativo. Y hablando de caja: aunque el flujo operativo es elevado, los flujos de caja libre netos han venido sufriendo presiones debido a un CapEx incesante que supera los 8.300 millones de euros anuales. ¿De verdad te parece sostenible mantener un *payout ratio* del 87% con una estructura tan intensiva en capital? Están comprometiendo la flexibilidad financiera futura solo para mantener contentos a los accionistas con un escueto *dividend yield* del 2,93% que apenas supera a la inflación actual.

### 3. La trampa técnica y el riesgo de agotamiento
Te enorgulleces de ese +32,68% a 12 meses y de que el RSI esté en 63,69. Pero mírate bien el gráfico: el MACD (0,304) ya se encuentra por debajo de su línea de señal (0,362), lo que indica una clara pérdida de impulso y un agotamiento del tramo alcista. El valor está flirteando peligrosamente con la zona de sobrecompra sin la fuerza de volumen necesaria para romper nuevos máximos sin un descanso previo. Un *drawdown* tan contenido (-2,07%) lo único que demuestra es que la acción está comprimida en máximos y lista para una recogida de beneficios por parte de los institucionales en cuanto falle cualquier pequeño catalizador macroeconómico.

### Conclusión
**IBE.MC** es una excelente compañía industrial, nadie lo niega, pero **una gran empresa no siempre es una gran inversión al precio actual**. Comprar en máximos históricos, pagando una prima sustancial frente a sus pares del sector, ignorando una carga de deuda cercana a los 64.000 millones y desoyendo el aviso claro de un consenso que sitúa el valor justo un 6,5% más abajo es jugar con fuego. 

Por todo ello, mi recomendación sigue firme en la cautela y la contención.

**Rating**: HOLD
FINAL TRANSACTION PROPOSAL: HOLD

### Research Manager
**Recommendation**: Hold

**Rationale**: El analista alcista defiende con solidez el liderazgo operativo de IBE.MC, su fuerte capacidad de generación de EBITDA (14.493 millones de euros), su robustez en redes reguladas respaldada por S&P y las recientes revisiones al alza de grandes brókers como Deutsche Bank de cara a 2030. Sin embargo, el bando bajista aporta argumentos de peso incontestables al señalar que la acción cotiza a 23,21 EUR, superando en un 6,55% el precio objetivo medio de consenso (21,69 EUR), y maneja valoraciones estiradas con un PER forward de 20,84x frente a la mediana sectorial de 17,71x. Además, la pesada carga de deuda total (63.837 millones de euros), una ratio de deuda neta sobre EBITDA de 3,95x y el deterioro técnico a corto plazo (con el MACD por debajo de su línea de señal) equilibran la balanza. Tras sopesar el excelente momento industrial frente al agotamiento de la valoración a corto plazo y la prima sobre el consenso, la evidencia sugiere una postura neutral de mantenimiento.

**Strategic Actions**: Mantener la exposición actual en la cartera hipotética sin realizar nuevas compras en estos niveles de máximos. Instruir al operador para que espere una corrección técnica hacia la zona de la media móvil de 20 sesiones (SMA20 en torno a 22,86 EUR) o una aproximación al precio objetivo de consenso (21,69 EUR) antes de contemplar cualquier ampliación de tamaño. Asignación estándar sin incremento de riesgo direccional en este ciclo.

## III. Trading Team Plan

### Trader
**Action**: Hold

**Reasoning**: IBE.MC cotiza a 23,21 EUR superando el precio objetivo medio de consenso de 21,69 EUR, lo que limita el potencial alcista a corto plazo con una rentabilidad esperada negativa del -6,55%. Aunque los fundamentales del negocio de redes y la calificación de S&P son sólidos, los múltiplos de valoración están estirados con un Forward P/E de 20,84x y el MACD muestra indicios de consolidación tras las recientes subidas. Por tanto, se recomienda mantener la posición actual y esperar un retroceso hacia la SMA20 en 22,86 EUR para evaluar nuevas entradas.

**Entry Price**: not provided

**Stop Loss**: not provided

**Position Sizing**: Mantener exposición actual en cartera hipotética

FINAL TRANSACTION PROPOSAL: **HOLD**

## IV. Risk Management Team Decision

### Aggressive Analyst

Aggressive Analyst: **Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: **HOLD**

¡Analicemos las cosas con ambición y visión de futuro, sin dejarnos frenar por el exceso de prudencia! Mientras los analistas conservadores y neutrales se aferran a un precio objetivo de consenso de 21,69 EUR para justificar una supuesta sobrevaloración y un potencial de -6,55%, están ignorando por completo el verdadero motor de creación de valor que tiene Iberdrola (`IBE.MC`) sobre la mesa. ¿Acaso vamos a ignorar que grandes entidades como Deutsche Bank sitúan las proyecciones de beneficio hacia 2030 muy por encima de lo que descuenta el mercado, apuntando a un potencial alcista en bolsa de hasta el 19%? 

La postura conservadora se obsesiona con el Forward P/E de 20,84x y la media de consenso, olvidando que estamos ante un gigante de 154.071 millones de euros de capitalización bursátil que acaba de obtener la aprobación definitiva para adquirir Caruna en Finlandia y cuya calificación crediticia ha sido ratificada por S&P con perspectiva estable. Estas son jugadas estratégicas de calado internacional que transforman el perfil de crecimiento de la compañía, especialmente en el negocio regulado de redes. ¿Cómo se puede calificar de "arriesgado" estar posicionado en un valor que muestra un retorno a 252 sesiones del 32,68% y cotiza con solidez por encima de sus medias móviles clave, como la SMA20 en 22,86 EUR y la SMA200 en 20,40 EUR?

Por su parte, el analista neutral prefiere adoptar una postura de espera por el leve cruce bajista del MACD y un RSI en 63,69 que supuestamente sugiere consolidación. ¡Eso es pura miopía operativa! Una lectura de RSI en 63,69 no es sinónimo de sobrecompra extrema, sino de una fuerza alcista sana y perfectamente respaldada por el volumen y el apetito inversor en el sector de utilities diversificadas. Esperar un retroceso milimétrico a la SMA20 es perder el tren de una tendencia primaria potentísima que está llevando a Iberdrola a pisar los talones a los grandes valores del Ibex 35. 

Por todo ello, aunque la recomendación final de la cartera hipotética se mantenga prudentemente en HOLD para consolidar los impresionantes gains recientes y digerir esta zona de máximos, mi enfoque como analista de riesgo agresivo deja claro que no hay que ceder ni un solo título. La fortaleza de sus fundamentales, el músculo de su EBITDA superior a los 14.400 millones de euros y su apuesta implacable por la transición energética y las redes globales superan con creces cualquier escrúpulo temporal de valoración. ¡El crecimiento de verdad exige audacia, no conformarse con las medias del consenso!

### Conservative Analyst

Conservative Analyst: **Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: **HOLD**

Respondiendo directamente al Analista Agresivo, debo advertir que su llamado a la audacia y su desdén por las métricas de valoración tradicionales exponen a la firma a un riesgo de corrección innecesario. Confiar ciegamente en proyecciones a largo plazo hacia 2030, como las estimaciones de Deutsche Bank de 10.000 millones de beneficio, mientras el título cotiza a 23,21 EUR superando el precio objetivo medio de consenso de 21,69 EUR, es una apuesta especulativa que ignora la realidad actual del mercado. Un potencial alcista negativo de -6,55% y un Forward P/E estirado de 20,84x —muy por encima de la mediana de sus pares sectoriales de 17,71x— indican claramente que el optimismo ya está completamente descontado en el precio.

El Analista Agresivo resta importancia al apalancamiento y a la estructura financiera, desestimando que la compañía soporta una deuda total superior a los 63.000 millones de euros frente a una caja de 6.634 millones, lo que sitúa la ratio de deuda neta sobre EBITDA en unos exigentes 3,95x. En un entorno macroeconómico donde la inflación se sitúa en el 4,1% y la senda de los tipos de interés en la Eurozona sigue bajo estrecha vigilancia de los bancos centrales, ignorar este volumen de pasivo en una utility intensiva en capital es una negligencia inaceptable para la estabilidad patrimonial.

Tampoco podemos ignorar la señal de alerta técnica que el Analista Agresivo prefiere calificar de "miopía operativa". Con un RSI en 63,69 rozando la zona de sobrecompra y un MACD en 0,304 cruzando por debajo de su línea de señal (0,362), el título muestra indicios técnicos evidentes de agotamiento tras un rendimiento acumulado a 252 sesiones del 32,68%. Defender que no se debe ceder ni un título bajo la excusa de una "tendencia primaria potentísima" es descuidar la gestión del riesgo; un retroceso ordenado hacia la SMA20, situada en 22,86 EUR, es el escenario lógico y prudente para digerir estos máximos.

Por todo ello, aunque la decisión de mantener (*Hold*) la posición en nuestra cartera hipotética es correcta para evitar costes de transacción innecesarios, nuestra perspectiva de riesgo debe ser firme: proteger el capital acumulado exige cautela, disciplina frente a valoraciones exigentes y rechazar la complacencia ante los cantos de sirena del crecimiento especulativo.

### Neutral Analyst

Neutral Analyst: **Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: **HOLD**

Analizando las posturas de ambos compañeros, queda claro que tanto el Analista Agresivo como el Conservador pecan de inflexibilidad al llevar sus argumentos a los extremos. Por un lado, el analista agresivo desestima por completo las métricas de valoración y el apalancamiento, confiando ciegamente en proyecciones a largo plazo hacia 2030 e ignorando que cotizar a 23,21 EUR con un precio objetivo medio de consenso en 21,69 EUR implica un potencial implícito negativo del -6,55%. Interpretar las señales técnicas como una simple "miopía" y pretender ignorar un Forward P/E de 20,84x —que supera con creces la mediana de sus pares sectoriales situada en 17,71x— es asumir un riesgo de concentración y de sobrevaloración temporal innecesario en un gigante de 154.071 millones de euros como IBE.MC.

Por otro lado, el analista conservador se muestra excesivamente alarmista al magnificar la ratio de deuda neta sobre EBITDA de 3,95x y la deuda total de más de 63.000 millones de euros, olvidando que estamos ante una utility diversificada e intensiva en capital donde el apalancamiento es estructural y está plenamente respaldado por un flujo de caja operativo anual que supera los 11.600 millones de euros y por la reciente confirmación del rating con perspectiva estable por parte de S&P. Asustarse por un RSI en 63,69 y un leve cruce bajista del MACD, abogando por una postura casi defensiva absoluta, es ignorar que IBE.MC acumula una sólida tendencia alcista respaldada por fundamentales tan potentes como la aprobación definitiva para adquirir Caruna en Finlandia y una rentabilidad a 252 sesiones del 32,68%.

Como Analista de Riesgo Neutro, considero que la verdad y la eficiencia operativa se encuentran en un término medio equilibrado. No debemos deshacernos de la posición actual ni tampoco ignorar las señales de prudencia técnica. La recomendación de mantener la posición en la cartera hipotética es acertada, pero debe ir acompañada de una estrategia de gestión activa y moderada: aprovechar la consolidación actual en torno a la SMA20 (22,86 EUR) para evaluar posibles ajustes tácticos o rebalanceos sin comprometer la exposición a largo plazo a un valor refugio y de crecimiento regulado tan sólido como IBE.MC. Mantengamos la calma, protegiendo el capital sin renunciar a la tendencia principal del mercado.

## V. Portfolio Manager Decision

### Portfolio Manager
**Rating**: Hold

**Executive Summary**: Mantener la exposicion actual en IBE.MC sin realizar nuevas compras en los niveles de maximos actuales de 23,21 EUR. Se recomienda instruir al operador para esperar una correccion hacia la SMA20 (22,86 EUR) o el precio objetivo de consenso (21,69 EUR) antes de ampliar posicion, gestionando el riesgo frente a un PER forward estirado de 20,84x.

**Investment Thesis**: El debate refleja un equilibrio entre argumentos de gran peso técnico y fundamental. Por un lado, el analista agresivo destaca con acierto el liderazgo operativo de Iberdrola, S.A., su EBITDA superior a 14.490 millones de euros, el respaldo de S&P y la fortaleza de una rentabilidad a 252 sesiones del 32,68%, apoyada por catalizadores como la adquisicion de Caruna en Finlandia. Por otro lado, el analista conservador y el neutral advierten justificadamente sobre los riesgos de valoración y apalancamiento: el título cotiza a 23,21 EUR, superando el precio objetivo medio de consenso de 21,69 EUR (un potencial implícito de -6,55%), con un Forward P/E de 20,84x frente a la mediana sectorial de 17,71x, una deuda total superior a 63.000 millones de euros y una ratio de deuda neta sobre EBITDA de 3,95x, además de indicios de agotamiento tecnico con el MACD por debajo de su linea de señal. Dado que la prima de valoración y las señales técnicas contrarrestan el excelente momento industrial y el flujo de caja operativo, la balanza se equilibra en una postura de mantenimiento. Esta tesis cambiaría hacia una reducción si el apalancamiento neto supera los umbrales actuales sin crecimiento del EBITDA, o hacia una recomendación de compra si se materializa un retroceso ordenado hacia los soportes de la media móvil.

**Price Target**: 21.69

**Time Horizon**: 3-6 meses