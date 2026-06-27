# FRONTEND_INTRO_DEVOPS_CASINO

SPA Angular 17 (standalone components) del **Casino Online** —  
Experiencia 3 de la asignatura **Introducción a Herramientas DevOps**.

> **Este repositorio incluye la configuración de Dockerización y CI/CD** necesaria para el despliegue automatizado en la infraestructura AWS de la Evaluación Parcial.

---

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Framework | Angular 17 — standalone components, signals, lazy routes |
| Lenguaje | TypeScript 5.4 |
| Animaciones | GSAP 3, Three.js (WebGL) |
| Estilos | CSS puro (design system Monaco Royal) |
| Servidor de Prod | Nginx (usando `default.conf.template`) |
| CI/CD Pipeline | GitHub Actions |

---

## Estructura del Proyecto Real
FRONTEND_INTRO_DEVOPS_CASINO/
├── .github/workflows/
│   └── deploy-frontend.yml               ← Workflow de CI/CD para GitHub Actions
├── src/
│   ├── index.html                        ← Punto de entrada HTML
│   ├── main.ts                           ← Bootstrap standalone
│   ├── styles.css                        ← Design system global (variables CSS)
│   ├── environments/
│   │   ├── environment.ts                ← Dev: apiBaseUrl = http://localhost:3000
│   │   └── environment.prod.ts           ← Prod: apiBaseUrl = '' (Reverse proxy)
│   └── app/                              ← Componentes y lógica Angular 17
├── angular.json                          ← Configuración del build de Angular
├── default.conf.template                 ← Plantilla de configuración para Nginx
├── Dockerfile                            ← Dockerfile multi-stage de producción
├── package.json
└── README.md

---

## Variables de Entorno y Estrategia de Reverse Proxy

En producción (`src/environments/environment.prod.ts`), la variable `apiBaseUrl` se define como una cadena vacía (`''`). Esto significa que el navegador web del usuario realizará peticiones relativas empleando el prefijo `/api/`.

Nginx intercepta estas llamadas en el puerto `80` mediante la configuración definida en `default.conf.template` y actúa como un **reverse proxy**, redirigiendo de forma interna el tráfico hacia el contenedor del backend en el puerto `3000`.

### Beneficios de este diseño:
* Evita problemas de **CORS** en el navegador del cliente.
* Centraliza el acceso seguro en un único punto de entrada expuesto.
* Mantiene las APIs protegidas dentro de la red del clúster.

---

## Proceso de Build Multi-Stage (Dockerfile)

El `Dockerfile` del proyecto está diseñado bajo una estrategia multi-stage para optimizar el almacenamiento:

1. **Etapa de Construcción (Build Stage):** Utiliza una imagen de Node.js para instalar dependencias y ejecutar `npm run build`.
2. **Distribución (Production Stage):** Angular 17 utiliza el nuevo *application builder* (Vite + esbuild), compilando los artefactos directamente en `dist/FRONTEND_INTRO_DEVOPS_CASINO/browser/`. Estos archivos estáticos son copiados hacia el directorio `/usr/share/nginx/html` de la imagen final de Nginx.

---

## Automatización CI/CD (`deploy-frontend.yml`)

El pipeline de automatización se encuentra configurado en `.github/workflows/deploy-frontend.yml` y se dispara automáticamente al realizar un `push` a la rama **`deploy`**. 

El flujo contempla:
1. Autenticación en la plataforma de **Amazon AWS** mediante secretos de repositorio.
2. Construcción de la imagen Docker optimizada.
3. Carga y registro de la imagen en **Amazon ECR**.
4. Actualización del servicio y despliegue de pods en el clúster de **Amazon EKS**.
