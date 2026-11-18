# Trabajo Final — QA Automation & Computer Vision

Wiki del proyecto **Automation Lab & OpenVisor**.  
Este repositorio implementa un entorno experimental completo para evaluar la localización y validación robusta de elementos web mediante **Visión por Computadora (OpenCV)** y **Reconocimiento Óptico de Caracteres (EasyOCR / Tesseract)** frente a las estrategias tradicionales basadas en el árbol DOM (`CSS`, `data-testid` y roles semánticos `get_by`).

---

## 🏗️ Arquitectura General del Ecosistema

El proyecto se divide en dos módulos principales dentro del repositorio:

1. **`automation-lab/` (Sujeto de Pruebas + Motor de Percepción Visual):**
   * **Backend API Centralizado (`FastAPI :8000`):** Provee lógica de negocio, catálogo de productos y estado de carrito idénticos para todos los ensayos.
   * **Tres Frontends Equivalentes (`React :3000`, `Angular :4200`, `Svelte :5173`):** Implementan el mismo flujo de e-commerce pero con variaciones deliberadas en el árbol DOM, semántica HTML, dimensiones de componentes e idioma.
   * **Microservicio `vision-service` (`FastAPI :8001`):** Motor desacoplado de visión artificial que combina *Multi-Template Matching* (`TM_CCOEFF_NORMED`), dilatación morfológica de máximos locales, lectura óptica en Regiones de Interés (ROI) con *EasyOCR*, Supresión de No-Máximos (NMS) y *Ranking Semántico Difuso*.
   * **Servidor Jenkins LTS (`:8088`):** Orquestador de Integración Continua configurado como código (JCasC + Job DSL).
2. **`automation-playwright/` (Framework Cliente E2E + Telemetría):**
   * Suite de pruebas en **Python 3.12 + Playwright + Pytest** estructurada bajo el patrón **Page Object Model (POM)**.
   * Soporta **5 estrategias de localización** (`base`, `getby`, `opencv`, `getby_full`, `opencv_full`), cosecha automatizada de plantillas (`harvest_templates.py`), auditoría visual con *Bounding Boxes* y generación de reportes científicos con gráficos en Base64 PNG.

```mermaid
flowchart TB
    subgraph Runner["Framework Cliente (automation-playwright)"]
        PYTEST["Pytest + Playwright (Patrón POM)"]
        STRAT["5 Estrategias: base | getby | opencv | getby_full | opencv_full"]
        PYTEST --> STRAT
    end

    subgraph Lab["Entorno Contenerizado (automation-lab / Docker Compose)"]
        VS["vision-service (:8001) - OpenCV + EasyOCR"]
        FE["3 Frontends: React (:3000) | Angular (:4200) | Svelte (:5173)"]
        BE["Backend API (:8000) - FastAPI + JSON Store"]
        JNK["Jenkins LTS (:8088) - 3 Pipelines CI/CD"]
        FE <--> BE
    end

    STRAT ==>|"Navegación, Captura PNG y mouse.click(x,y)"| FE
    STRAT <==>|"POST /api/vision/detect (ElementCandidate)"| VS
    JNK -.->|"Orquesta ejecución vía pw-agent"| PYTEST
```

---

## 🌐 Mapa de Servicios y Puertos Locales

Una vez levantado el entorno con `docker compose`, los siguientes servicios quedan disponibles en tu máquina local:

| Servicio | Contenedor Docker | URL Local | Credenciales / Notas |
| :--- | :--- | :--- | :--- |
| **Backend API** | `automation-lab-backend` | `http://localhost:8000/docs` | Swagger UI / `/health` |
| **Vision Service API** | `automation-lab-vision` | `http://localhost:8001/docs` | Swagger UI / `/health` |
| **Frontend React** | `automation-lab-react` | `http://localhost:3000` | `admin@test.com` / `123456` |
| **Frontend Angular** | `automation-lab-angular` | `http://localhost:4200` | `admin@test.com` / `123456` |
| **Frontend Svelte** | `automation-lab-svelte` | `http://localhost:5173` | `admin@test.com` / `123456` |
| **Jenkins LTS** | `automation-lab-jenkins` | `http://localhost:8088` | Usuario: `admin` / Pass: `admin123` |

---

## 📚 Índice de Guías de la Wiki

1. 🛠️ **[1. Instalación y Puesta en Marcha](1.-Instalacion-y-Puesta-en-Marcha):** Requisitos previos, levantamiento de contenedores Docker y configuración del entorno virtual `.venv`.
2. 👁️ **[2. Microservicio de Visión (OpenVisor API)](2.-Microservicio-de-Vision-OpenVisor-API):** Documentación de los endpoints REST, parámetros de configuración y contrato JSON `ElementCandidate`.
3. 🧪 **[3. Ejecución de Pruebas y Estrategias Playwright](3.-Ejecucion-de-Pruebas-y-Estrategias-Playwright):** Cómo cosechar plantillas visuales (`harvest_templates.py`), ejecutar cada estrategia por CLI e interpretar las capturas de auditoría.
4. ⚙️ **[4. CI/CD con Jenkins y Reportes Científicos](4.-CI-CD-con-Jenkins-y-Reportes-Cientificos):** Conexión del agente local en Windows (`pw-agent`) y guía de los 3 pipelines (`harvest-templates`, `run-e2e-tests` y `historical-dashboard`).
5. 🛟 **[5. Troubleshooting y FAQ](5.-Troubleshooting-y-FAQ):** Solución rápida a problemas frecuentes (huella de sistema operativo `.harvested_os`, versión de Java, *Cold Start* de OCR y limpieza de estado).
