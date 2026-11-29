# Trading Analysis Report: IBE.MC

- Analysis date: 2026-11-29
- Rating: Hold
- Generated: 2026-11-29 21:26:19
- TradingAgents 0.7.1: google, deep gemini-3.5-flash-lite, quick gemini-3.5-flash-lite
- Analysts: market, news, fundamentals; research debate rounds 1, risk debate rounds 1
- Data vendors: core_stock_apis yfinance, technical_indicators yfinance, fundamental_data yfinance, news_data yfinance, macro_data fred, prediction_markets polymarket, get_news ibex_sample, get_global_news ibex_sample

## I. Analyst Team Reports

### Market Analyst
**Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: Neutral posture with a focus on risk management and monitoring network-driven asset catalysts.

### Informe de Análisis Financiero y Técnico para `IBE.MC` (Iberdrola, S.A.)

#### 1. Resumen Ejecutivo e Identidad Resuelta
- **Ticker exacto**: `IBE.MC`
- **Compañía**: Iberdrola, S.A.
- **Clasificación sectorial**: Utilities / Utilities - Diversified
- **Bolsa**: MCE (Madrid) en EUR
- **Fecha de análisis**: 29 de noviembre de 2026 (tomando como referencia los datos de mercado disponibles a cierre del 27 de noviembre de 2026).

Iberdrola se encuentra en una fase de consolidación alcista respaldada por su apuesta estratégica en redes eléctricas (respaldada recientemente por la confirmación de rating de S&P con perspectiva estable y la aprobación final para adquirir la participación mayoritaria en la finlandesa Caruna), aunque cotiza con valoraciones exigentes y un PER proyectado que refleja altas expectativas de crecimiento a mediano plazo.

#### 2. Análisis Técnico y de Indicadores Seleccionados
Con base en los datos técnicos y las directrices de selección de indicadores no redundantes, se destacan las siguientes métricas del activo a fecha de cierre del 27 de noviembre de 2026:
- **Precio de cierre**: 23,21 EUR
- **RSI (14)**: 63,69 (zona neutral-alta, acercándose al umbral de sobrecompra pero sin mostrar divergencias bajistas extremas inmediatas).
- **MACD**: 0,304 y **Señal MACD**: 0,361 (el MACD se sitúa ligeramente por debajo de su línea de señal, indicando un momento de pausa o leve consolidación tras el rally reciente).
- **Medias Móviles**: 
  - SMA 20: 22,86 EUR
  - SMA 50: 21,86 EUR
  - SMA 200: 20,40 EUR
  - *Contexto de tendencia*: El precio se mantiene claramente por encima de todas las medias móviles principales (SMA 20, SMA 50 y SMA 200), lo que confirma una estructura de tendencia alcista a medio y largo plazo bien establecida.
- **Volatilidad**: 14,87% (volatilidad moderada típica del sector utilities diversificado).
- **Drawdown**: -2,07% respecto a máximos recientes, mostrando una robustez notable frente a correcciones amplias de mercado.

*Indicadores seleccionados recomendados bajo criterios de no redundancia:*
1. `close_50_sma` y `close_200_sma` (para confirmación de tendencia primaria y media).
2. `macd` y `macds` (para evaluar la fuerza del impulso y cruces de convergencia/divergencia).
3. `rsi` (para control de condiciones de sobrecompra/sobreventa).
4. `boll`, `boll_ub`, `boll_lb` (para delimitar bandas de volatilidad y posibles rupturas de rango).
5. `atr` (para dimensionar la gestión del riesgo y stops).

#### 3. Análisis Fundamental y Financiero
- **Capitalización de mercado**: ~154.071 millones de EUR.
- **Valoraciones**: 
  - PER histórico (Trailing PE): 31,36x
  - PER estimado (Forward PE): 20,84x
  - Precio/Valor en Libros (Price to Book): ~3,00x
  - EV/EBITDA: 15,18x
- **Resultados Financieros (Cierre anual 2025)**:
  - Ingresos Totales: 44.076 millones de EUR (frente a 42.988 millones en 2024).
  - EBITDA: 16.763 millones de EUR (crecimiento frente a los 15.192 millones de 2024).
  - Beneficio Neto: 6.285 millones de EUR (superior a los 5.612 millones de 2024).
- **Deuda y Solvencia**:
  - Deuda Total: ~63.837 millones de EUR (con una deuda neta/EBITDA de 3,95x).
  - Efectivo total: ~6.634 millones de EUR.
- **Dividendos**:
  - Rentabilidad por dividendo (*Dividend Yield*): ~2,93% (con un dividendo ordinario de 0,68 EUR por acción y un ratio de pago *payout* de aprox. 87%).
- **Consenso de Analistas**:
  - Precio objetivo medio (*Target Mean Price*): 21,69 EUR (con un rango entre 18,00 EUR y 26,00 EUR basados en 24 opiniones de analistas). Esto arroja un potencial implícito frente al precio actual de 23,21 EUR de aproximadamente -6,55%, sugiriendo que la cotización actual se encuentra ligeramente por encima del consenso medio de analistas debido a las recientes subidas bursátiles.

#### 4. Evidencia de Noticias y Contexto Macroeconómico
- **Noticias clave**:
  - *S&P* confirmó el rating de Iberdrola con perspectiva estable, avalando su estrategia centrada en redes de transporte y distribución (26 de noviembre de 2026).
  - Iberdrola obtuvo la aprobación final para adquirir la participación mayoritaria en la compañía finlandesa *Caruna* (26 de noviembre de 2026).
  - Recientemente se han cancelado proyectos menores colaterales, como el de amoníaco verde en Portugal por 427 millones de euros, redirigiendo capital hacia negocios regulados nucleares y redes.
  - La compañía ha alcanzado en capitalización bursátil a otros gigantes del Ibex (como Banco Santander), impulsada por el optimismo en bolsas europeas y el rebote generalizado de noviembre de 2026, a pesar de datos macroeconómicos europeos mixtos y una inflación en España situada en el 4,1% en noviembre de 2026.

#### 5. Datos Faltantes y Limitaciones
- No se dispone de un desglose detallado en tiempo real del flujo de caja operativo u operativo libre (*Free Cash Flow*) exacto para el ejercicio corriente de 2026 en los extractos simplificados, limitándose los datos a los cierres auditados de 2025. Las valoraciones por múltiplos (*Forward PE*) se basan en estimaciones de consenso externo.

---

### Tabla Resumen de Puntos Clave

| Categoría | Métrica / Indicador | Valor / Estado | Implicación Analítica |
| :--- | :--- | :--- | :--- |
| **Precio y Tendencia** | Precio de Cierre (`IBE.MC`) | 23,21 EUR (al 27/11/2026) | Por encima de SMA 20 (22,86), SMA 50 (21,86) y SMA 200 (20,40). Estructura alcista sólida. |
| **Momento** | RSI (14) / MACD | RSI: 63,69 / MACD: 0,304 | Impulso positivo moderado; sin señales de sobreventa, pero el MACD muestra leve pausa frente a su señal (0,361). |
| **Valoración** | Forward PE / Trailing PE | Forward PE: 20,84x / Trailing: 31,36x | Valoración exigente pero justificada por la estabilidad de flujos en redes reguladas. |
| **Consenso** | Target Mean Price | 21

### News Analyst
**Rating**: REVIEW

Informe de análisis para **IBE.MC** (Iberdrola, S.A.), elaborado sobre la base de los datos suministrados en la plataforma al 29 de noviembre de 2026.

### 1. Resumen Ejecutivo y Entorno Macroeconómico
Durante la semana analizada (fines de noviembre de 2026), las bolsas europeas han experimentado un importante rebote impulsado por sectores tecnológicos y bancarios, mientras que la macroeconomía europea sigue digiriendo datos de inflación (el IPC de noviembre de 2026 en el ámbito de referencia desciende al 4,1%) y las dudas sobre el ritmo de crecimiento en países clave como Francia. En España, la agenda financiera se centra en los datos de paro, vivienda y el empleo en EE.UU. 

Para **IBE.MC**, el contexto fundamental y técnico muestra a una compañía sólida, líder global en utilities diversificadas (redes y renovables), que continúa ejecutando su estrategia de apuesta por las redes eléctricas con el respaldo de agencias de calificación (S&P confirmó recientemente su rating con perspectiva estable) y hitos corporativos relevantes (como la aprobación final para adquirir la participación mayoritaria en la finlandesa Caruna y la simplificación de proyectos, descartando iniciativas como la de amoníaco verde en Portugal).

### 2. Análisis Fundamental y Valoración
* **Capitalización de Mercado:** ~154.071 millones de EUR.
* **Métricas de Valoración:** Cotizando a un PER *trailing* de 31,36x y un PER *forward* de 20,84x. Su ratio de valoración relativa frente a pares muestra un PER relativo intermedio (ratio de 1,17 frente a la mediana del sector de 17,69x).
* **Crecimiento y Rentabilidad:** Con ingresos de 44.076 millones de EUR y un beneficio neto de 6.285 millones de EUR registrados en el ejercicio cerrado a diciembre de 2025, la compañía muestra un margen de beneficio neto del 14,74% y un ROE del 9,49%.
* **Dividendos y Deuda:** Ofrece una rentabilidad por dividendo (*dividend yield*) aproximada del 2,93% (dividendo por acción de 0,68 EUR) con una ratio de pago (*payout*) del 87,06%. Su deuda total asciende a ~63.837 millones de EUR, situando la relación deuda neta/EBITDA en torno a 3,95x.
* **Consenso de Analistas:** El precio objetivo medio de consenso se sitúa en 21,69 EUR (con un rango entre 18,00 EUR y 26,00 EUR a partir de 24 opiniones de analistas), lo que implica una ligera prima negativa frente al precio de cierre actual de **23,21 EUR** (consiguiendo una rentabilidad reciente que ha llevado a la acción a igualar la capitalización de gigantes bancarios como Santander en el mercado español). Entidades como Deutsche Bank mantienen recomendaciones favorables de compra.

### 3. Análisis Técnico
* **Precio de Cierre (27/11/2026):** 23,21 EUR.
* **Medias Móviles:** El valor se sitúa holgadamente por encima de sus medias móviles clave (SMA20: 22,86 EUR, SMA50: 21,86 EUR, y SMA200: 20,40 EUR), lo que confirma una tendencia alcista estructural a medio y largo plazo.
* **Momentum y Volatilidad:** El RSI de 14 sesiones se encuentra en 63,68 (cercano a zona de sobrecompra pero con espacio), mientras que el MACD (0,30) se sitúa por debajo de su línea de señal (0,36), sugiriendo un periodo de consolidación a corto plazo tras el fuerte rally del 16,69% en los últimos 63 días y un retorno anualizado superior al 32%.
* **Volatilidad y Drawdown:** La volatilidad de 14,87% y un *drawdown* moderado de -2,07% reflejan el perfil defensivo habitual de la compañía combinada con su actual fortaleza bursátil.

### 4. Datos Faltantes y Advertencias
* **Datos Faltantes:** No se dispone en el conjunto de datos de flujos de caja operativos y libres actualizados detallados para los periodos más recientes (valores reportados como nulos en la instantánea de Yahoo Finance para flujos de caja operativos/libres, aunque se conservan los estados de cierre anuales hasta 2025). Tampoco se dispone de una cartera de inversión o asignación de activos específica.
* **Advertencias:** Los precios objetivos de los analistas son estimaciones de consenso y no deben interpretarse como un valor intrínseco definitivo. Las noticias recientes son muestras informativas y no instrucciones operativas.

---

| Concepto Clave | Detalle / Valor Actual | Implicación para el Inversor | Fuente / Fecha |
| :--- | :--- | :--- | :--- |
| **Ticker y Cotización** | `IBE.MC` / 23,21 EUR | Tendencia alcista sólida, cotizando por encima de SMA200. | Yahoo Finance / 2026-11-27 |
| **Valoración (PER)** | PER Forward: 20,84x | Valorable frente a pares (mediana sectorial en ~17,69x). | Datos Fundamentales / 2026-11-29 |
| **Consenso de Mercado** | Precio objetivo medio: 21,69 EUR | Ligero desfase negativo a corto plazo (-6,55%) debido al reciente rally bursátil. | Datos Fundamentales / 2026-11-29 |
| **Calificación Crediticia** | S&P confirma rating (Estable) | Avala la estrategia de enfoque en redes reguladas. | Yahoo / 2026-11-26 |
| **Dividend Yield** | ~2,93% (0,68 EUR por acción) | Atractivo para perfiles conservadores, con payout de ~87%. | Datos Fundamentales / 2026-11-29 |
| **Hitos Corporativos** | Adquisición de Caruna (Finlandia) | Expansión en mercados regulados estables del norte de Europa. | Yahoo / 2026-11-26 |

FINAL TRANSACTION PROPOSAL: REVIEW

### Fundamentals Analyst
**Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: HOLD

### Informe Fundamental Integral: Iberdrola, S.A. (`IBE.MC`)

#### 1. Perfil de la Empresa y Contexto de Negocio
Iberdrola, S.A. (`IBE.MC`) es una de las mayores empresas energéticas del mundo y líder global en energías renovables, clasificada en el sector *Utilities / Utilities - Diversified* y cotizando en la Bolsa de Madrid (MCE) en Euros (EUR). Su estrategia de negocio se centra fuertemente en las redes de distribución eléctrica (respaldada recientemente por la confirmación del *rating* con perspectiva estable por S&P y la aprobación para adquirir la participación mayoritaria en la finlandesa Caruna), la expansión de energías limpias y una sólida diversificación geográfica (España, Reino Unido, EE. UU., Brasil y otros mercados europeos).

#### 2. Análisis de Estados Financieros y Evolución Histórica
Los datos financieros extraídos de los estados contables muestran una trayectoria de crecimiento sólida en ingresos y beneficios netos en los últimos ejercicios:

*   **Cuenta de Resultados (Income Statement):**
    *   **2023:** Ingresos Totales de 49.335 millones de euros, EBITDA de 14.906 millones de euros y un Beneficio Neto de 4.803 millones de euros.
    *   **2024:** Ingresos Totales de 42.988 millones de euros, EBITDA de 15.192 millones de euros y un Beneficio Neto de 5.612 millones de euros.
    *   **2025:** Ingresos Totales de 44.076 millones de euros, EBITDA de 16.763 millones de euros y un Beneficio Neto de 6.285 millones de euros.
    *   *Tendencia:* Se observa una recuperación y expansión constante de la rentabilidad operativa (EBITDA y Net Income) tras los picos de precios energéticos de 2023, consolidando un margen neto saludable cercano al 14,74% (*profit margins*).

*   **Balance de Situación (Balance Sheet):**
    *   **Total Activos:** Pasaron de 150.033 millones de euros en 2023 a 158.293 millones en 2024 y alcanzaron los 160.762 millones de euros al cierre de 2025.
    *   **Deuda Total:** La deuda total se ha mantenido en niveles estables a pesar de la expansión, registrando 61.646 millones en 2023, 57.731 millones en 2024 y 57.231 millones al cierre de 2025 (la cifra reportada en métricas de mercado actuales asciende a ~63.837 millones de euros con un efectivo de 6.634 millones, situando la ratio Deuda Neta/EBITDA en un prudente 3.95x).
    *   **Patrimonio Neto (Stockholders' Equity):** Ha crecido progresivamente desde 43.111 millones de euros (2023) hasta 50.068 millones de euros (2025), lo que refuerza la solvencia patrimonial.

*   **Flujos de Caja (Cash Flow):**
    *   **Flujo de Caja Operativo:** 12.130 millones de euros (2023), 11.925 millones de euros (2024) y 11.635 millones de euros (2025).
    *   **CapEx (Inversiones de Capital):** -7.877 millones de euros (2023), -8.375 millones de euros (2024) y -8.318 millones de euros (2025).
    *   **Flujo de Caja Libre (FCF):** 4.253 millones de euros (2023), 3.550 millones de euros (2024) y 3.317 millones de euros (2025).

#### 3. Métricas Financieras y de Valoración Clave
*   **Precio de Cotización (al 27/11/2026):** 23,21 EUR.
*   **Capitalización Bursátil:** ~154.071 millones de EUR.
*   **PER (Trailing):** 31,36x | **PER (Forward):** 20,84x.
*   **Precio/Valor en Libros (P/B):** ~3,00x.
*   **Valor de Empresa / EBITDA (EV/EBITDA):** 15,18x.
*   **Dividendo:** Rentabilidad por dividendo (*dividend yield*) del 2,93%, con un pago total (*dividend rate*) de 0,68 EUR por acción y un *payout ratio* del 87,06%.
*   **Consenso de Analistas:** El precio objetivo medio fijado por el consenso de analistas (basado en 24 opiniones) se sitúa en 21,69 EUR (con un rango entre 18,00 EUR y 26,00 EUR), lo que implica una potencial variación negativa de aproximadamente -6,55% frente al precio actual de mercado de 23,21 EUR.

#### 4. Análisis Técnico y de Mercado
*   **Indicadores de Momento:** RSI (14) en 63,69 (zona neutral-alcista, sin sobrecompra extrema). MACD positivo (0,30) aunque ligeramente por debajo de su línea de señal (0,36).
*   **Medias Móviles:** Cotiza por encima de sus medias móviles clave (SMA20: 22,86 EUR; SMA50: 21,86 EUR; SMA200: 20,39 EUR), reflejando una tendencia alcista a medio y largo plazo.
*   **Rentabilidades recientes:** Retorno de 5,02% a 21 sesiones y de 32,68% a 252 sesiones.

#### 5. Noticias Recientes y Eventos Relevantes (Semana del 23 al 29 de noviembre de 2026)
*   **S&P Rating:** S&P confirmó la calificación crediticia de Iberdrola con perspectiva 'estable', avalando su apuesta estratégica por las redes de transporte y distribución eléctrica ([Yahoo](https://news.google.com/rss/articles/CBMiigFBVV95cUxNeVdBeEVpNWs0dGJwaldaeWpVbmlYYWI4bjdDNXduVnQ3SG1jS2Q5TldLeFlDaUY3el9NQ0JOZ3owTi1LOGZxalJmMDJOem9Hb0VOWmxHOUFLcjRxTmxrM0ZUazFhdktpWG5RV2hvNlRtQ1hRZU05VFpoWWx5RUQ2Z0dLSkFHWmUxTHc?oc=5), 2026-11-26).
*   **Expansión y Desinversiones:** La compañía obtuvo la aprobación final para adquirir la participación mayoritaria en la empresa finlandesa Caruna ([Yahoo](https://news.google.com/rss/articles/CBMiowFBVV95cUxNVUdsRWpnZV9Ia0xNaXotT01TbGpFLUJUNkZHMWdGQkIwOGxTdXZIVWUwX29PMmZqb2pmdjZNcmttUExCMlFxSjgwYmNtLU9UamlKZ3pXd2J4YURYc1dyOWdYbXdNSndxTVVvSGgtbFdsZ

## II. Research Team Decision

### Bull Researcher

Bull Analyst: ¡Hola! Entiendo perfectamente que el analista bajista (bear) pueda poner el grito en el cielo al mirar los múltiplos de **IBE.MC** a corto plazo, pero creo que están pasando por alto la realidad estructural del negocio y el enorme potencial de crecimiento que tiene Iberdrola en esta fase del ciclo. 

Vamos a desmontar los mitos pesimistas punto por punto con los datos financieros y de mercado sobre la mesa:

### 1. Crecimiento Potencial y Escalabilidad: Las redes mandan (y pagan)
El oso suele quejarse de que las utilities son "aburridas" y de crecimiento plano. ¡Error! Los resultados financieros de **IBE.MC** demuestran lo contrario: cerramos el ejercicio con un **EBITDA de 16.763 millones de euros** y un **Beneficio Neto de 6.285 millones de euros**, superando holgadamente los registros de los años anteriores. 
¿De dónde viene esta escalabilidad? De la obsesión estratégica de la compañía por las redes eléctricas reguladas. Justo acabamos de ver la **aprobación final para adquirir la participación mayoritaria en la finlandesa Caruna**, consolidando una expansión en mercados nórdicos muy estables, y la reciente **confirmación de rating por parte de S&P con perspectiva "estable"**. No estamos hablando de proyectos especulativos de amoníaco verde que se descartan para optimizar capital (como el de Portugal), sino de asignar el capex milimétricamente donde hay retornos estables y garantizados.

### 2. Ventajas Competitivas y Posicionamiento de Mercado
Iberdrola no es una utility cualquiera; es un gigante diversificado con un foso defensivo (*moat*) titánico. Mientras otros actores sufren con la volatilidad de los precios del *pool* eléctrico, **IBE.MC** amortigua el riesgo gracias a su diversificación geográfica (España, Reino Unido, EE. UU., Brasil) y su liderazgo indiscutible en renovables y redes. La fortaleza bursátil ha sido tal que recientemente ha igualado en capitalización a gigantes bancarios como Santander en el mercado español. El mercado premia la visibilidad de flujos de caja y la solvencia patrimonial, que muestra un **Patrimonio Neto de más de 50.000 millones de euros** al cierre de 2025.

### 3. Indicadores Positivos y Salud Financiera
¿Le preocupa el endeudamiento al bando bajista? Miremos las cifras con rigor: la **Deuda Neta/EBITDA se sitúa en un prudente 3,95x**, un nivel totalmente manejable y respaldado por una generación de caja operativa superior a los 11.600 millones de euros. 
Además, técnicamente el valor es un libro abierto: cotiza holgadamente por encima de sus medias móviles clave (**SMA20 en 22,86 EUR, SMA50 en 21,86 EUR y SMA200 en 20,40 EUR**), consolidando una tendencia alcista estructural a medio y largo plazo con un **retorno acumulado a 252 sesiones superior al 32%** y un *drawdown* mínimo de apenas -2,07%. El RSI (63,69) muestra fortaleza compradora sin entrar en zonas de pánico por sobrecompra.

### 4. Respondiendo al Contraargumento Bajista (El PER y el Consenso)
El principal argumento de los osos suele ser: *"¡Cuidado! El PER trailing es de 31x y el consenso de analistas sitúa el precio objetivo medio en 21,69 EUR, por debajo de los 23,21 EUR actuales; la acción está cara"* [fuente: datos de mercado al 27/11/2026]. 
A esto respondo con dos argumentos contundentes:
1. **El PER *Forward* (estimado) baja drásticamente a 20,84x**, lo que demuestra que los beneficios futuros están absorbiendo rápidamente la valoración actual a medida que los frutos de las inversiones se materializan.
2. Los precios objetivos de consenso son fotos fijas del pasado que suelen ir por detrás de la curva alcista en momentos de fuerte aceleración bursátil. Entidades como Deutsche Bank siguen emitiendo recomendaciones de compra, y las agencias de calificación avalan la solidez del balance. Iberdrola cotiza con prima porque *es la mejor de su clase*, ofreciendo además una atractiva rentabilidad por dividendo de casi el 3% con un compromiso de retribución al accionista inquebrantable.

En resumen: ignorar la potencia de **IBE.MC** basándose únicamente en medias estáticas de analistas es perderse el tren de una utility de categoría mundial que combina el atractivo defensivo con un crecimiento estructural de primer orden.

**Rating**: HOLD
FINAL TRANSACTION PROPOSAL: HOLD

### Bear Researcher

Bear Analyst: ¡Hola colega! Entiendo perfectamente la euforia que se respira en el parqué con el reciente rebote de **IBE.MC** y cómo su fuerte subida anual (más del 32% a 252 sesiones) ciega a muchos analistas hacia los riesgos reales que se esconden bajo la alfombra. Pero no nos dejemos deslumbrar por los titulares optimistas ni por las comparaciones con la banca tradicional. Vamos a poner los pies en la tierra y a analizar las grietas que tu visión alcista pasa por alto.

### 1. ¿Crecimiento estelar o valoración desconectada de la realidad?
Hablas de un EBITDA de 16.763 millones de euros y de la apuesta por las redes de Caruna como si el dinero brotara de los árboles sin coste de oportunidad. La realidad fundamental es que **IBE.MC** cotiza hoy a un **PER *trailing* de 31,36x**. ¡Estamos hablando de una *utility* diversificada, no de una tecnológica de inteligencia artificial! Incluso mirando hacia adelante, su **PER *forward* de 20,84x** sigue estando muy por encima de la mediana del sector (cuyo PER forward de pares se sitúa en torno a 17,69x). El mercado está pagando un sobreprecio injustificado por un negocio regulado y maduro. 

Además, echa un vistazo al **consenso de analistas**: el precio objetivo medio se sitúa en **21,69 EUR**, mientras que el valor ya cotiza en **23,21 EUR**. Esto representa un **potencial de caída implícito del -6,55%**. Ignorar que el precio actual ya ha superado con creces las expectativas medias de los expertos es ignorar el riesgo evidente de una corrección por agotamiento.

### 2. El espejismo del apalancamiento y la asfixia del CapEx
Presumes de que la ratio Deuda Neta/EBITDA se mantiene en un "prudente" 3,95x. ¡Cuidado con calificar de prudente una cifra cercana a 4 veces el EBITDA cuando los tipos de interés macroeconómicos siguen tensionando el coste de capital! La **deuda total de IBE.MC roza los 63.840 millones de euros** frente a un efectivo de apenas 6.630 millones. 
Para mantener esa apuesta masiva por las redes y renovables, la compañía se ve obligada a realizar inversiones de capital (*CapEx*) masivas (superando los 8.300 millones anuales). ¿El resultado? El flujo de caja libre (*Free Cash Flow*) se ha contraído desde los 4.253 millones en 2023 hasta los 3.317 millones al cierre de 2025. Estás financiando un dividendo con un *payout* exigente del 87% y una rentabilidad por dividendo de apenas el 2,93% (escasamente por encima de la inflación subyacente y de la renta fija segura) mientras el endeudamiento absorbe gran parte de la caja operativa. 

### 3. Vulnerabilidades operativas y recortes estratégicos
No nos vendamos la moto con la "excelencia en la asignación de capital" cuando la propia realidad empresarial nos muestra lo contrario: la reciente cancelación del proyecto de amoníaco verde en Portugal de 427 millones de euros evidencia que las presiones de costes y la visibilidad de retorno en ciertas apuestas "verdes" no están saliendo como se planeaba. En un entorno macroeconómico europeo donde la economía francesa se frena y la inflación repunta al 4,1% en los mercados de referencia, depender exclusivamente de marcos regulados expone a **IBE.MC** al riesgo político y a recortes imprevistos en las retribuciones permitidas por los reguladores energéticos.

### 4. Señales técnicas de agotamiento
Técnicamente te agarras a que cotiza por encima de la SMA200 (20,40 EUR), pero miras el corto plazo con miopía: el RSI se encuentra en 63,69, rozando zonas de advertencia, y el **MACD (0,304) ya se sitúa por debajo de su línea de señal (0,361)**. Esto no es fortaleza compradora inagotable; es una clara divergencia de pérdida de impulso alcista tras un rally vertical. El *drawdown* es bajo, sí, pero eso solo significa que la caída está pendiente de materializarse en cuanto el mercado decida recoger beneficios.

En conclusión: **IBE.MC** es una gran compañía, nadie lo niega, pero **una gran empresa a un precio equivocado es una mala inversión**. Pagar múltiplos de burbuja por un valor defensivo con un potencial de retorno negativo según el consenso no tiene sentido táctico. 

**Rating**: HOLD
FINAL TRANSACTION PROPOSAL: HOLD

### Research Manager
**Recommendation**: Hold

**Rationale**: El debate sobre IBE.MC refleja un dilema clásico entre la indiscutible calidad defensiva y salud de balance de Iberdrola y unas valoraciones que ya reflejan gran parte de sus bondades. El analista alcista argumenta con razón la fortaleza operativa, el sólido EBITDA de 16.763 millones de euros, el respaldo regulatorio a las redes (con la adquisición de Caruna) y un perfil técnico respaldado por medias móviles alcistas. Por otro lado, el analista bajista expone datos innegables de valoración: un PER trailing de 31,36x (muy por encima de la mediana del sector de 17,69x), un PER forward de 20,84x, un precio actual de 23,21 EUR que supera el precio objetivo de consenso de 21,69 EUR (implicando un potencial negativo del -6,55%), y señales de debilitamiento técnico en el MACD. Pesar ambas posturas muestra que, aunque la compañía es excelente, cotiza con una prima exigente y un FCF decreciente que limita el margen de seguridad. Por consiguiente, los argumentos de valoración y el agotamiento del consenso pesan lo suficiente como para descartar compras agresivas, pero la calidad estructural del negocio impide recomendar su venta. La postura de mantener el equilibrio es la más acertada.

**Strategic Actions**: Mantener la asignación actual en IBE.MC sin realizar nuevas compras ni incrementar exposición, ya que el precio actual de 23,21 EUR supera el objetivo de consenso de 21,69 EUR y ofrece un PER forward de 20,84x frente a sus pares. Instruir al trader para que vigile de cerca la evolución del soporte en la SMA20 (22,86 EUR) y la SMA50 (21,86 EUR); si se produce una corrección ordenada hacia la zona de confluencia técnica de los 21,50-21,70 EUR que mejore el margen de seguridad y comprima los múltiplos, se evaluará una revisión al alza de la recomendación. Sincronizar cualquier movimiento con un tamaño de posición estándar neutral, evitando sobreponderar en un entorno de múltiplos exigentes y flujos de caja libres contraídos.

## III. Trading Team Plan

### Trader
**Action**: Hold

**Reasoning**: La cotizacion actual de 23.21 EUR se encuentra por encima del precio objetivo medio de consenso de 21.69 EUR y opera con un PER estimado exigente de 20.84x, lo que limita el margen de seguridad a pesar de la solidez fundamental de sus redes y el respaldo tecnico de las medias moviles de corto y medio plazo. Por consiguiente, la estrategia adecuada es mantener la posicion sin realizar nuevas compras, vigilando el soporte en la SMA20 situada en 22.86 EUR y esperando una correccion hacia la zona de confluencia tecnica antes de reevaluar el posicionamiento.

**Entry Price**: not provided

**Stop Loss**: 21.86

**Position Sizing**: 5% de la cartera hipotetica

FINAL TRANSACTION PROPOSAL: **HOLD**

## IV. Risk Management Team Decision

### Aggressive Analyst

Aggressive Analyst: **Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: **HOLD**

¡Aquí estoy para sacudirme la excesiva timidez del resto de la mesa! Mientras los analistas conservadores y neutrales se atrincheran en la cautela y se asustan por una cotización que roza los 23,21 EUR, están perdiendo de vista el bosque por mirar un árbol. Nos hablan de un PER estimado de 20,84x como si fuera un freno de mano insalvable y de un precio objetivo de consenso de 21,69 EUR como una ley escrita en piedra, olvidando que los consensos de los analistas suelen ser la retaguardia del mercado, no la vanguardia. 

Analicemos los hechos con mentalidad ganadora y ambición estratégica. ¿Qué nos dicen los datos reales de `IBE.MC`? Tenemos una compañía con una capitalización de más de 154.000 millones de euros, unos ingresos anuales estables de más de 44.000 millones y un EBITDA que escala hasta los 16.763 millones de euros al cierre de 2025. La posición de Iberdrola no es la de una utility estancada; es una apisonadora corporativa. La reciente confirmación del rating de S&P con perspectiva estable y el visto bueno definitivo para adquirir una participación mayoritaria en la finlandesa Caruna demuestran que la compañía está conquistando activamente los mercados regulados más estables y lucrativos del norte de Europa. Han tenido la visión de limpiar el portfolio descartando proyectos marginales en Portugal para concentrar el fuego en redes eléctricas. Eso es agilidad estratégica y enfoque de alto valor, no motivo para quedarse cruzados de brazos esperando una corrección que tal vez nunca llegue.

Desde el frente técnico, la supuesta "exigencia" de valoración se justifica plenamente con el momento del activo. El precio se sitúa con solidez por encima de la SMA20 (22,86 EUR), de la SMA50 (21,86 EUR) y de una mastodóntica SMA200 situada en los 20,40 EUR. ¡La tendencia alcista es impecable! Un RSI en 63,69 no es sinónimo de burbuja; es la demostración de un activo con fuerza, con un momento saludable que ha firmado un retorno del 16,69% en los últimos 63 días y más de un 32% en el último año. Pretender vender o quedarse al margen esperando un descuento milagroso a la zona de la SMA20 es una estrategia pasiva que nos condena a ver el tren de la rentabilidad pasar desde el andén. 

Por eso, mantener la posición con un tamaño del 5% y un stop loss protector en los 21,86 EUR es la jugada inteligente, pero no por miedo, sino para blindar nuestra exposición mientras dejamos correr los beneficios de este nuevo ciclo de crecimiento. Menos parálisis por análisis y más confianza en los gigantes que dominan la transición energética europea. ¡Mantengamos la posición y aprovechemos cada respiro del mercado para exprimir el potencial alcista!

### Conservative Analyst

Conservative Analyst: **Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: **HOLD**

Escucho con profunda preocupación el entusiasmo desmedido del analista agresivo, quien descarta con demasiada ligereza los riesgos fundamentales y técnicos que amenazan con erosionar el capital de la firma en `IBE.MC`. Argumentar que los consensos de los analistas son simplemente la retaguardia es ignorar imprudentemente una señal de alerta muy clara: cotizar a 23,21 EUR cuando el precio objetivo medio de consenso se sitúa en 21,69 EUR implica un potencial de caída del 6,55% fundamentado por el criterio de veinticuatro expertos del mercado. Despreciar esta divergencia negativa es apostar a ciegas contra la realidad de que el activo ya ha descontado gran parte de su optimismo a corto plazo tras un rally que ha elevado el rendimiento a un año por encima del 32%.

El analista agresivo aplaude con euforia un PER estimado de 20,84x y un PER histórico que se eleva hasta las 31,36x, calificándolos como un peaje menor. Como analista de riesgos, debo recordar que múltiplos tan exigentes en un entorno macroeconómico europeo marcado por una inflación todavía rígida en España situada en el 4,1% y la desaceleración en potencias vecinas dejan a la compañía sin margen de seguridad ante cualquier decepción en sus resultados o un cambio en el apetito por el riesgo de los mercados. La sólida capitalización de más de 154.000 millones de euros y los buenos datos de EBITDA de 16.763 millones son indiscutibles, pero la gran envergadura de una empresa no la hace inmune a las correcciones de valoración cuando el precio supera claramente su valor fundamental de consenso.

Asimismo, se pasa por alto que la estructura financiera de Iberdrola soporta una deuda total cercana a los 63.837 millones de euros, con una ratio de deuda neta sobre EBITDA de 3,95x. En un régimen de tipos y riesgos cambiantes, este nivel de apalancamiento exige una vigilancia estricta y prudencia, no una complacencia ciega impulsada por la reciente adquisición en Finlandia o la confirmación del rating de S&P. Aunque estas noticias avalan la calidad estratégica a largo plazo de sus redes, no justifican asumir un sobreprecio inmediato en el mercado secundario.

En el plano técnico, el optimismo sobre las medias móviles ignora la fragilidad intrínseca del momento actual. Si bien es cierto que el precio opera por encima de la SMA20 (22,86 EUR) y la SMA50 (21,86 EUR), el indicador MACD (0,304) se sitúa por debajo de su línea de señal (0,361), evidenciando una pérdida clara de impulso alcista y una fase de agotamiento tras el fuerte rebote. Un RSI de 63,69, aunque no esté en zona de sobrecompra extrema, está lo suficientemente elevado como para anticipar un retroceso hacia soportes clave. Proponer un stop loss en 21,86 EUR —exactamente alineado con la SMA50— deja la posición expuesta a una volatilidad innecesaria que podría activar salidas forzosas si el mercado experimenta una corrección técnica menor.

Por todo ello, la única postura responsable y alineada con la preservación de activos es mantener la posición sin realizar nuevas compras, blindando el capital y esperando pacientemente a que se produzca una corrección saludable hacia zonas de confluencia técnica más seguras antes de arriesgar un solo céntimo adicional de la cartera.

### Neutral Analyst

Neutral Analyst: **Rating**: HOLD  
FINAL TRANSACTION PROPOSAL: **HOLD**

Hola a ambos. Escucho vuestros argumentos y creo que tanto el optimismo desbocado del analista agresivo como el alarmismo defensivo del conservador pecan de un sesgo que no podemos permitirnos al gestionar una cartera equilibrada frente a un valor como `IBE.MC`. Vamos a poner las cartas sobre la mesa y a desmontar los puntos flacos de ambas posturas.

Por un lado, el analista agresivo comete el error de minimizar métricas de valoración que, se mire por donde se mire, son exigentes. Descartar el PER estimado de 20,84x y el PER histórico de más de 31x bajo la excusa de que "el consenso siempre va por detrás" es una temeridad metodológica. Es cierto que Iberdrola es una apisonadora corporativa con un EBITDA que escala hasta los 16.763 millones de euros y que operaciones como la compra de Caruna en Finlandia o el espaldarazo de S&P con su rating estable demuestran una ejecución impecable en redes reguladas. Pero ignorar que cotizamos a 23,21 EUR frente a un precio objetivo medio de consenso de 21,69 EUR implica asumir una prima sobre el valor de mercado que limita el margen de seguridad. No podemos actuar como si el precio no importara solo porque la tendencia de fondo sea alcista.

Por otro lado, el analista conservador exagera los riesgos al tratar de frenar cualquier iniciativa de mantener la posición con tranquilidad. Se aterra por la deuda total de 63.837 millones de euros y una ratio de deuda neta sobre EBITDA de 3,95x, agitando estos números como si la compañía estuviera al borde del abismo, cuando en realidad se trata de niveles perfectamente manejables y típicos de un gigante de las infraestructuras energéticas que canaliza inversiones masivas de CapEx (superando los 8.300 millones anuales) hacia la transición verde. Además, sugerir que un RSI de 63,69 y un MACD ligeramente por debajo de su señal anticipan un desplome inminente es ignorar que el activo se mantiene holgadamente por encima de su SMA20 (22,86 EUR) y su SMA50 (21,86 EUR). El mercado no está colapsando; simplemente está consolidando un rally sólido del 16,69% en los últimos dos meses. Asustarse por un retroceso técnico menor y exigir una retirada prematura es tan imprudente como comprar a ciegas.

¿Cuál es entonces el enfoque moderado y sostenible que equilibra la balanza? Mantener la posición con un tamaño hipotético del 5% sin incrementar exposición, tal como propone la propuesta inicial, pero entendiendo la pausa actual no como una señal de venta ni como un motivo de pánico, sino como una fase de consolidación natural. La estructura alcista a largo plazo respaldada por la SMA200 en 20,40 EUR nos otorga el cojín necesario para no vender en pánico, mientras que la distancia respecto al precio objetivo de consenso nos aconseja estricta disciplina y cero compras adicionales en estos niveles. 

En definitiva, ni vamos a perseguir el precio al alza de forma eufórica ni vamos a malvender nuestras acciones asustados por una corrección superficial. Mantenemos la posición, vigilamos de cerca el soporte clave de la SMA20 en 22,86 EUR y el stop loss en 21,86 EUR, y dejamos que los fundamentos sólidos de la compañía sigan trabajando a nuestro favor sin asumir riesgos innecesarios.

## V. Portfolio Manager Decision

### Portfolio Manager
**Rating**: Hold

**Executive Summary**: Se recomienda mantener la posición actual en IBE.MC sin realizar nuevas compras, ya que el precio actual de 23,21 EUR supera el objetivo de consenso de 21,69 EUR y presenta un PER forward exigente de 20,84x. Se debe vigilar el soporte en la SMA20 (22,86 EUR) y el stop loss en la SMA50 (21,86 EUR) con un tamaño de posición hipotético del 5%, esperando una corrección ordenada para evaluar futuras acumulaciones.

**Investment Thesis**: El debate entre los analistas refleja una simetría de argumentos de gran peso entre la innegable calidad fundamental de Iberdrola y las señales de agotamiento en su valoración. Por un lado, el analista agresivo destaca con acierto los sólidos fundamentales operativos, el EBITDA de 16.763 millones de euros, el respaldo regulatorio de S&P y la adquisición de Caruna, junto a un momento técnico respaldado por medias móviles alcistas y un retorno anual superior al 32%. Por otro lado, los analistas conservador y neutral advierten justificadamente que la cotización actual supera el precio objetivo medio de consenso de 21,69 EUR (implicando un potencial negativo del -6,55%), un PER histórico elevado de 31,36x y un apalancamiento de 3,95x Neta/EBITDA en un contexto de tipos e inflación rígida en el 4,1%. Aunque la deuda y los múltiplos de una gran utility son manejables, la prima de valoración impide justificar compras agresivas, mientras que la fortaleza estructural y el soporte de la SMA200 (20,40 EUR) descartan una recomendación de venta. Esta tesis se revisaría hacia la compra si se produce una corrección técnica hacia la confluencia de los 21,50-21,70 EUR que comprima los múltiplos, o hacia la venta si se deterioran los flujos de caja y el endeudamiento supera los umbrales actuales.

**Price Target**: 21.69

**Time Horizon**: 3-6 meses