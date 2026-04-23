# Iceberg Health — Auditoría clínica automatizada para pacientes polifarmacéuticos

> **Case study**. Plataforma SaaS de auditoría clínica que transforma
> historiales médicos no estructurados en alertas deterministas.
> Combina NLP sobre LLM con un motor de reglas farmacológicas
> contrastado contra la base CIMA de la AEMPS. Código propietario;
> este repositorio documenta el diseño, las decisiones técnicas y el
> despliegue.

![Status](https://img.shields.io/badge/status-case%20study-blue)
![Python](https://img.shields.io/badge/python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?logo=fastapi)
![HTMX](https://img.shields.io/badge/HTMX-1.9-3366CC)
![AWS](https://img.shields.io/badge/AWS-ECS%20%2B%20S3%20%2B%20IAM-FF9900?logo=amazonaws&logoColor=white)
![License](https://img.shields.io/badge/docs-CC%20BY--SA%204.0-lightgrey)

---

## El problema clínico

Los médicos de atención primaria y los geriatras tratan a diario con
pacientes **polifarmacéuticos** (10 o más fármacos al día). Revisar
manualmente un historial no estructurado — redactado a menudo en
lenguaje coloquial, con frases del tipo *"toma paracetamol por la mañana
y a veces adiro"* — para detectar interacciones graves, ajustes de
dosis por función renal, contraindicaciones por embarazo o lactancia,
alergias cruzadas o incapacidad para triturar comprimidos (disfagia),
consume entre **15 y 30 minutos por paciente**.

Este proceso manual es propenso al error humano y es causa habitual
de ingresos hospitalarios por toxicidad farmacológica o fallos de
prescripción.

## La solución

Iceberg Health automatiza esa revisión exhaustiva mediante un flujo
de tres fases, reduciendo el tiempo por paciente a **menos de un
minuto** sin sacrificar trazabilidad ni fiabilidad clínica.

```
  HISTORIAL CLÍNICO  (texto libre, no estructurado)
         │
         ▼
  ┌──────────────────────────────────────────────────────┐
  │ Fase 1 — Extracción NLP vía LLM                     │
  │   • Claude Sonnet 4.6 (API OpenRouter)              │
  │   • Prompt engineering estructurado                 │
  │   • Salida: JSON con paciente, patologías y          │
  │     medicación (dosis, vía, posología)               │
  └────────────────────┬─────────────────────────────────┘
                       ▼
  ┌──────────────────────────────────────────────────────┐
  │ Fase 2 — Taxonomía farmacológica                    │
  │   • Normalización de fármacos a familias             │
  │     canónicas (AINE, ISRS, benzodiacepinas, etc.)    │
  │   • Fuzzy matching contra vademécum                  │
  │   • Análisis de cronofarmacología clínica            │
  └────────────────────┬─────────────────────────────────┘
                       ▼
  ┌──────────────────────────────────────────────────────┐
  │ Fase 3 — Auditoría determinista                      │
  │   • Motor de reglas sobre base CIMA (AEMPS)          │
  │   • ~30 000 fármacos indexados                       │
  │   • Cero alucinaciones: el LLM extrae, Pandas audita │
  │   • Salida: alertas clínicas trazables por fuente    │
  └────────────────────┬─────────────────────────────────┘
                       ▼
  INFORME DE AUDITORÍA  (interacciones + contraindicaciones + ajustes)
```

## Decisiones técnicas destacadas

### LLM para extracción, Pandas para decisión

Un LLM de propósito general es excelente leyendo lenguaje médico
informal e infiriendo estructura (sexo, edad, patologías, fármacos con
posología). Es pésimo, en cambio, **tomando decisiones clínicas**: su
salida es probabilística y no auditable.

El diseño invierte la responsabilidad: el LLM **solo extrae** texto
libre a JSON estructurado, y toda la lógica de evaluación (interacción,
contraindicación, ajuste de dosis) vive en un **motor determinista en
Pandas** que se contrasta contra la base oficial de CIMA (AEMPS). El
resultado es **cero alucinaciones clínicas** y trazabilidad completa:
cada alerta referencia su fila exacta en el vademécum.

### Base CIMA como *source of truth*

CIMA es la base pública de la Agencia Española de Medicamentos y
Productos Sanitarios. Contiene más de 30 000 fármacos comercializados
en España con principio activo, grupo terapéutico, contraindicaciones
y advertencias. Integrarla como fuente única elimina la necesidad de
mantener un vademécum propio y garantiza que las alertas siguen las
fichas técnicas aprobadas por el regulador.

### Fuzzy matching propio para reconciliar nomenclatura

El médico escribe "adiro", la ficha CIMA lo registra como "ácido
acetilsalicílico 100 mg comprimidos gastrorresistentes". Ambos apuntan
al mismo principio activo pero son strings muy distintos. El sistema
incluye una capa de *fuzzy matching* propia que normaliza menciones
coloquiales al registro canónico antes de entrar al motor de reglas.

### Reactividad sin framework pesado: HTMX + Tailwind + Jinja2

La UI es reactiva sin SPA. Los formularios y resultados se renderizan
como fragmentos HTML parciales desde FastAPI y se inyectan vía HTMX en
el DOM. Tiempo de carga inicial por debajo de 100 ms y sin bundle de
JavaScript que mantener. Para un producto sanitario que pasará
auditorías de seguridad, menos dependencias significa menos superficie
de ataque.

### Despliegue sobre AWS ECS + Fargate

La plataforma se despliega como servicio contenedorizado sobre
**Amazon ECS Fargate**, con:

- **Imagen Docker** publicada en ECR.
- **S3** para persistencia de informes generados y assets estáticos.
- **IAM roles** mínimos por servicio (principio de privilegio mínimo).
- **CloudWatch Logs** centralizado para auditoría y depuración.
- **Secrets Manager** para las claves de API (OpenRouter, etc.),
  nunca en variables de entorno en texto plano.

La elección de Fargate sobre EC2 mantiene la infraestructura sin
gestión de servidores, lo cual simplifica la evidencia ante las
auditorías de seguridad habituales en el sector salud.

## Stack

| Capa | Tecnología |
|---|---|
| Backend | Python 3.10+, FastAPI |
| NLP | Claude Sonnet 4.6 vía OpenRouter + prompt engineering estructurado |
| Motor de reglas | Pandas, NumPy, fuzzy matching propio |
| Frontend | HTMX, Tailwind CSS, Jinja2 |
| Fuente de datos | CIMA (AEMPS) — ~30 000 registros |
| Despliegue | AWS ECS Fargate, ECR, S3, IAM, CloudWatch, Secrets Manager |
| Observabilidad | CloudWatch Logs + métricas de latencia por fase |

## Impacto

| Métrica                | Proceso tradicional            | Con Iceberg Health           |
|------------------------|--------------------------------|------------------------------|
| Tiempo de auditoría    | 15 – 30 min por paciente       | **< 1 min**                  |
| Fiabilidad             | Dependiente del factor humano  | **100 % determinista y trazable** |
| UX                     | Software hospitalario heredado | Reactivo (HTMX, sin recargas) |
| Fuente de datos        | Vademécum local desactualizado | **CIMA oficial actualizado** |

## Estado del código

El código fuente **no es público** y forma parte del producto
comercial de Iceberg Datum Analytics. Este repositorio documenta el
diseño, la arquitectura y las decisiones técnicas del sistema; no
contiene los módulos de producción.

## Screenshots

*Pendientes de incorporar al repositorio: diagrama de despliegue AWS y
captura del informe de auditoría sobre un caso sintético.*

---

*Desarrollado como parte del ecosistema de soluciones Iceberg Datum
Analytics.*

## Licencia

Este case study está publicado bajo
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). El
código fuente del producto es propietario y no está cubierto por esta
licencia.
