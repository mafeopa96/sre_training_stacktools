# 🚀 SRE Learning Stack: 2026 & Beyond

![SRE Status](https://img.shields.io/badge/SRE-Standards_2026-blue)
![License](https://img.shields.io/badge/License-MIT-green)

Una guía integral y conjunto de herramientas curadas para ingenieros de **Site Reliability Engineering (SRE)**. Este repositorio está diseñado para profesionales que inician su formación a partir de 2026, integrando los pilares clásicos de Google con las nuevas fronteras de la IA y la observabilidad unificada.

---

## 📋 Tabla de Contenido
1. [Visión General](#-visión-general)
2. [Unidad 1: Diseño y Confiabilidad](#-unidad-1-diseño-y-confiabilidad)
3. [Unidad 2: Observabilidad y OpenTelemetry](#-unidad-2-observabilidad-y-opentelemetry)
4. [Stack Tecnológico Recomendado](#-stack-tecnológico-recomendado)
5. [Bibliografía Técnica (APA 7)](#-bibliografía-técnica-apa-7)

---

## 🎯 Visión General
Este repositorio busca cerrar la brecha entre la infraestructura tradicional y los sistemas autónomos. El enfoque principal es la **Ingeniería de Observabilidad**, permitiendo que el SRE no solo detecte fallos, sino que comprenda la causa raíz en sistemas distribuidos de alta complejidad.

---

## 🏛️ Unidad 1: Diseño y Confiabilidad (Semanas 1–5)
*Antes del fallo: Diseño y compromisos de confiabilidad.*

### Conceptos Clave
* **Definición de Compromisos:** Establecimiento de SLIs, SLOs y SLAs como lenguaje común entre negocio e ingeniería.
* **Resiliencia de Hardware y Software:** Diseño de sistemas con estabilidad estática.
* **Graceful Degradation:** Implementación de patrones *Circuit Breaker* y *Bulkhead* para evitar fallos en cascada.

> "Un incidente solo es un fracaso si no se aprende nada de él." — *Anatomy of an Incident, Google.*

---

## 🔍 Unidad 2: Observabilidad y OpenTelemetry (Semanas 6–11)
*Durante la operación: Visibilidad continua del sistema.*

La observabilidad en 2026 se centra en la **correlación de señales**. No basta con tener datos aislados; necesitamos entender el contexto completo de cada transacción.

### 🔭 OpenTelemetry (OTel)
Es el estándar de facto para la instrumentación. El stack utiliza OTel para recopilar:
* **Trazas Distribuidas:** Visualización del flujo de peticiones entre microservicios (Jaeger).
* **Métricas:** Datos agregados para análisis de tendencias (Prometheus).
* **Logs:** Eventos estructurados para análisis forense (Loki/ELK).



### 🤖 AI Reliability Engineering (AIRE)
Introducción al monitoreo de modelos de lenguaje y sistemas de IA:
* **TTFT (Time to First Token):** Nueva métrica crítica de latencia.
* **TPOT (Time Per Output Token):** Medición del rendimiento de generación.
* **Degradación Silenciosa:** Detección de sesgos y alucinaciones antes de que afecten al usuario final.

---

## 🛠️ Stack Tecnológico Recomendado

| Categoría | Herramientas | Propósito |
| :--- | :--- | :--- |
| **Orquestación** | Kubernetes | Gestión de contenedores y auto-reparación. |
| **Recolección** | OpenTelemetry Collector | Procesamiento unificado de telemetría. |
| **Métricas** | Prometheus + Grafana | Dashboards y alertas basadas en SLOs. |
| **Trazas** | Jaeger | Depuración de latencia en microservicios. |
| **Gestión de IA** | LangSmith / Arize | Observabilidad específica para LLMs. |

---

## 📚 Bibliografía Técnica (APA 7)

### Libros Fundamentales
* **Majumdar, S., Fontes, G., & Shoup, R. (2022).** *Observability Engineering: Achieving Predictability in Complex Systems*. O’Reilly Media, Inc.
* **Beyer, B., Jones, C., Petoff, J., & Murphy, N. R. (2016).** *Site Reliability Engineering: How Google Runs Production Systems*. O'Reilly Media, Inc.
* **Burns, B., Beda, J., & Hightower, K. (2024).** *Kubernetes: Up and Running* (3a ed.). O’Reilly Media, Inc.

### Guías y Whitepapers de Google SRE
* **Google. (2022).** *Anatomy of an Incident*. [PDF].
* **Google. (2022).** *Enterprise Roadmap to SRE*. [PDF].
* **Google. (2022).** *Incident Metrics in SRE*. [PDF].

---

## 🤝 Contribuciones
Si deseas agregar una herramienta, patrón de diseño o actualización sobre SRE para el futuro, por favor abre un **Pull Request**.

**Mantenido por:** MARIA FERNANDA OCHOA PAIPILLA
**Año:** 2026
