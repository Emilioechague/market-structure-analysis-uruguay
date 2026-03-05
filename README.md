# 📊 Análisis de Estructura de Mercado — Organización Industrial

> Trabajo académico realizado para la materia **Organización Industrial** (2024) en la Universidad ORT Uruguay — Licenciatura en Economía.

El proyecto analiza la estructura competitiva de tres industrias de bebidas en Uruguay utilizando datos de panel (2011–2016), construyendo índices estáticos y dinámicos de concentración y poder de mercado.

---

## 📋 Contenido del Trabajo

### Parte I — Mercado Relevante
Análisis del concepto de mercado relevante aplicado al caso práctico del **mercado de farmacias en Uruguay**, basado en el Informe ASUNTO Nº 51/2021 del MEF. Se evalúan las dimensiones de producto y geográfica, con una posición crítica sobre los límites definidos.

### Parte II — Análisis de Estructura de Mercado
Estudio de tres sectores a nivel CIIU utilizando la Encuesta de Actividad Económica:

| CIIU | Industria |
|---|---|
| 1102 | Elaboración de vinos |
| 1103 | Elaboración de bebidas malteadas y de malta |
| 1104 | Elaboración de bebidas no alcohólicas y aguas embotelladas |

**Índices construidos:**

- **Inversa del número de firmas** — proxy de concentración por cantidad de empresas
- **Ratios de concentración C₂ y C₄** — participación acumulada de las mayores firmas
- **Índice de Hirschman-Herfindahl (HHI)** — concentración ponderada por cuota de mercado
- **Índice de inestabilidad** — dinámica de las cuotas de mercado en el tiempo
- **Índices de entrada y salida** — turbulencia del mercado
- **Índice de Lerner** — poder de mercado sectorial (aproximado por (ventas - costos) / ventas)
- **Curvas de concentración** — análisis comparativo entre sectores
- **Elasticidad precio de la demanda** — aproximada mediante HHI/Lerner

### Parte III — Mercado de Dos Lados
Análisis del paper *"Economics of Payment Cards: A Status Report"* (Bolt & Chakravorti, 2008). Se estudian los efectos de red, la estructura de precios asimétrica, el modelo de cuatro partes y las implicancias para política de competencia en mercados de plataformas.

---

## 🔍 Principales Hallazgos

- Los tres sectores muestran HHI superior a 2.500 puntos, considerados **anticompetitivos** bajo estándares internacionales.
- Contrario a la intuición, el sector **1104 (bebidas no alcohólicas)** presenta la mayor concentración medida por HHI, a pesar de tener más firmas que el 1103.
- El sector **1103 (bebidas malteadas)** muestra el mayor índice de Lerner, sugiriendo el mayor poder de fijación de precios, posiblemente por menor regulación de precios y mayor diferenciación de producto.
- El sector **1102 (vinos)** es el más competitivo en términos relativos, aunque su concentración crece sostenidamente entre 2011 y 2016.
- Las elasticidades precio estimadas van de **inelástica para el vino** (ε ≈ 0.7) a **elástica para el agua embotellada** (ε ≈ 1.5).

---

## 🗂️ Estructura del Repositorio

```
organizacion-industrial-2024/
│
├── README.md
├── Obligatorio_Organizacion_Industrial.pdf   ← informe completo
├── Obligatorio.do                            ← código Stata: limpieza y construcción de índices
└── estructura_del_mercado_por_CIIU.xlsx      ← cálculos de índices y visualizaciones en Excel
```

> La base de datos original (`.dta`) no se incluye por restricciones de uso del dataset.

---

## 🛠️ Herramientas

- **Stata** — limpieza de datos y construcción de índices de concentración
- **Microsoft Excel** — tablas dinámicas, cálculo de índices complementarios y visualizaciones

---

## 📚 Referencias

- Bolt, W., & Chakravorti, S. (2008). *Economics of payment cards: A status report*. Economic Perspectives, 32(4).
- Ministerio de Economía y Finanzas (2021). *ASUNTO Nº 51/2021: Mercado de las Farmacias – Medida Preparatoria*. Montevideo.

---

## 👥 Autores

**Camila Amiassorho · Emilio Echagüe · Sofía Viera**  
Universidad ORT Uruguay — Facultad de Administración y Ciencias Sociales  
Docente: Flavia Roldán | Junio 2024
