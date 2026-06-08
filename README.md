# 🚗 Análisis del Mercado de Autopartes — EE.UU.
> **Data Analyst Portfolio Project** | Python · Pandas · Plotly · NHTSA API

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightblue?logo=pandas)
![Plotly](https://img.shields.io/badge/Plotly-5.x-purple?logo=plotly)
![API](https://img.shields.io/badge/API-NHTSA%20Public-green)
![Status](https://img.shields.io/badge/Status-Completado-success)

---

## 🎯 Objetivo

Analizar el ecosistema de vehículos registrados en EE.UU. utilizando datos públicos de la **NHTSA (National Highway Traffic Safety Administration)** para identificar oportunidades de negocio en el mercado de autopartes.

---

## 🔍 Preguntas que responde este análisis

1. ¿Qué marcas dominan el mercado y cuánta cuota concentran?
2. ¿Qué segmento (Americano / Asiático / Europeo) ofrece mejor oportunidad de margen?
3. ¿Cómo ha evolucionado la diversidad de modelos en los últimos 15 años?
4. ¿Qué marcas representan mayor oportunidad para un distribuidor de repuestos?
5. ¿Qué recomendaciones concretas emergen para mejorar el mercado?

---

## 📊 Hallazgos Principales

| Hallazgo | Detalle |
|----------|---------|
| 🏆 Toyota lidera el mercado | 14.1% de cuota — mayor que Ford y Chevrolet |
| 💎 Los repuestos europeos tienen 2.5x mayor índice de precio | BMW (~$185) vs Hyundai (~$68) |
| 📈 Hyundai y Kia en expansión | Crecimiento sostenido de modelos desde 2018 |
| 🎯 Top 3 concentran 39% del mercado | Toyota + Ford + Chevrolet = core del inventario ideal |
| 🌍 El segmento asiático domina en volumen | ~44% del mercado total analizado |

---

## 📁 Estructura del Proyecto

```
📦 analisis-autopartes/
├── 📓 notebooks/
│   └── analisis_mercado_autopartes.ipynb   # Análisis completo
├── 📊 data/
│   ├── mercado_autopartes_clean.csv         # Dataset procesado
│   └── evolucion_temporal.csv               # Serie temporal de modelos
├── 🖼️ assets/
│   └── dashboard_preview.png                # Captura del dashboard
├── 📄 README.md
└── 📋 requirements.txt
```

---

## 🌐 API Utilizada

**NHTSA Vehicle Information API**  
- 🔗 Documentación: https://vpic.nhtsa.dot.gov/api/
- ✅ Pública y gratuita
- 📦 Sin autenticación requerida

### Endpoints utilizados:
```
GET /getallmakes?format=json
GET /getmodelsformake/{marca}?format=json
GET /getmodelsformakeyear/make/{marca}/modelyear/{año}?format=json
```

---

## ⚙️ Instalación

```bash
git clone https://github.com/tu-usuario/analisis-autopartes
cd analisis-autopartes
pip install -r requirements.txt
jupyter notebook notebooks/analisis_mercado_autopartes.ipynb
```

---

## 📦 Dependencias

```
requests>=2.31.0
pandas>=2.0.0
numpy>=1.24.0
plotly>=5.18.0
jupyter>=1.0.0
```

---

## 🚀 Recomendaciones Estratégicas

### 1. 🎯 Priorización de Inventario
Asignar el **60–70% del inventario** a Toyota, Ford y Chevrolet antes de diversificar, usando el Score de Oportunidad calculado en el análisis.

### 2. 💎 Estrategia de Margen en Segmento Europeo
BMW y Mercedes tienen índice de repuesto 2.5x superior. Alta rentabilidad aunque bajo volumen.

### 3. 📦 Gestión Predictiva de Stock
Cruzar antigüedad del parque vehicular con modelos más frecuentes para anticipar rotación de repuestos.

### 4. 🔄 Segmento Asiático en Expansión
Hyundai y Kia = volumen creciente + precios accesibles. Ideal para distribuidores orientados a escala.

### 5. 🤖 Automatización de Alertas
Conectar esta API con sistemas de inventario para anticipar demanda de nuevos modelos.

---

## 👤 Autor

**David**  
Data Analyst | Python · SQL · Pandas · Plotly  
🔗 [LinkedIn](https://linkedin.com/in/davidardizzonedev) | 💻 [GitHub](https://github.com/ardizzone88)

---

*Este proyecto forma parte de mi portafolio profesional de análisis de datos.*
