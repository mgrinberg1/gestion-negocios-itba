# Área: Finanzas

> Framework público del eje financiero. Se nutre de la materia **Gestión Financiera**
> (finanzas corporativas). Cuando exista `material/gestion-financiera.md` (capa privada
> con la notación y los ejercicios exactos de la cátedra), priorizar ese enfoque para
> responder "como se dio en la cursada".
>
> **Nota:** el eje que el ITBA llama "finanzas y criptoeconomía" mezcla dos cosas
> distintas. Lo *financiero-corporativo* se ve en **Gestión Financiera** (este archivo).
> Lo *cripto/blockchain* es una electiva aparte (ver materia Blockchain) — no confundir.

## Qué cubre

Cómo se financia una empresa, cómo se valúan sus activos y proyectos, y cómo se decide
invertir bajo riesgo. Perfil marcadamente cuantitativo: acá se calcula en Excel, no se opina.
Los tres pilares que la cátedra repite: **Valor Tiempo del Dinero · Valuación · Riesgo**.

## Bloques y frameworks núcleo

**1. Análisis financiero (leer un balance)**
Índices de liquidez, endeudamiento, rotación y rentabilidad; Estado de Origen y Aplicación
de Fondos (EOAF). Clave del enfoque de la cátedra: cuando faltan datos, se resuelve armando
un **sistema de ecuaciones** entre las cuentas y sus variaciones. Indicadores estrella:
ROE (desagregado en rentabilidad operativa × apalancamiento financiero × apalancamiento
fiscal), ROP/Basic Earning Power, EVA y NOPAT.

**2. Valor tiempo del dinero (VTD)**
Un peso hoy vale más que uno mañana. Manejo de tasas (nominal vs efectiva, conversiones,
tasa implícita, relación de Fisher para inflación), anualidades, y los cuatro **sistemas de
amortización de préstamos** — francés (cuota constante), alemán (amortización constante),
americano/bullet (todo al final) y directo (interés sobre capital inicial). Los cuatro son
equivalentes en valor presente.

**3. Bonos**
Un bono vale el valor presente de su flujo futuro descontado a una tasa `r` que refleja el
riesgo. Estructuras (bullet, amortización parcial, cupón cero), YTM (=TIR del flujo),
**duration** como medida de sensibilidad al tipo de interés, valor técnico y paridad.
Descomposición de `r`: libre de riesgo + riesgo país (soberano) + riesgo empresa (corporativo).

**4. Riesgo y portfolio**
El riesgo relevante es el que no se puede diversificar. Rendimiento esperado y desvío por
escenarios; volatilidad y correlación de un portfolio; principio de diversificación; y
**CAPM** (Rᵢ = rf + β·(rm − rf)) para estimar el rendimiento exigido a un activo según su
beta. Valuación de acciones por Gordon-Shapiro.

**5. Derivados**
Forwards, futuros, opciones (call/put) y swaps como instrumentos de cobertura y arbitraje.
El precio forward se deduce armando la tabla de ingresos/egresos que, por no-arbitraje, debe
sumar cero (juego de suma cero).

**6. Presupuesto de capital (decidir un proyecto)** — el más aplicable a un negocio real
Se construye el **flujo de fondos incremental** del proyecto (solo lo nuevo, después de
impuestos, incluyendo inversión en capital de trabajo, **sin costos hundidos** y sin los
intereses del financiamiento) y se lo evalúa:
- **VAN** = −Inversión + Σ flujos descontados a la TREMA (tasa mínima aceptable, derivada del
  WACC). Regla: VAN > 0 crea valor → aprobar.
- **TIR** vs TREMA: aprobar si TIR > TREMA. Ante conflicto con el VAN (proyectos excluyentes,
  flujos no convencionales), mandar el VAN.
- **CAE** (costo anual equivalente) para comparar alternativas de distinta vida útil.

## Cómo aplicarlo a un caso real (modo copiloto)

1. **Definir los flujos** incrementales, después de impuestos, sin costos hundidos.
2. **Elegir y justificar la tasa** (TREMA/WACC) acorde al riesgo. La tasa define el resultado.
3. **Calcular VAN** (y TIR de apoyo).
4. **Sensibilidad:** mover el supuesto que sostiene el resultado. Un VAN positivo que se da
   vuelta con un cambio chico no es una decisión sólida.

## Errores típicos a marcar

- Meter costos hundidos, o los intereses del financiamiento, en el flujo del proyecto.
- Descontar a una tasa que no refleja el riesgo del proyecto.
- Confundir rentabilidad contable con flujo de caja.
- Usar TIR a ciegas en proyectos mutuamente excluyentes o con flujos no convencionales.

## Conexiones con otras áreas

Se apoya en **contabilidad** (Contabilidad Gerencial y Sistemas Contables: de dónde salen los
números y el costeo) y alimenta **estrategia y emprendedorismo** (qué proyectos/negocios
priorizar, valuación) y **toma de decisiones** (modelización cuantitativa de la elección).
