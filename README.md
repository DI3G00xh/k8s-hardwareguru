# HardwareGuru - Orquestación en Kubernetes (`k8s-hardwareguru`)

Repositorio central de infraestructura para desplegar y orquestar el ecosistema de microservicios de **HardwareGuru** en **Kubernetes** utilizando **Helm** y **Git Submodules**.

---

## 1. Arquitectura Desplegada en el Clúster

El Helm Chart (`k8s/microservice-orchest`) levanta automáticamente **8 Pods** y sus respectivos **Services** dentro del clúster:

| Servicio K8s | Tipo | Puerto(s) | Imagen Docker Local / Oficial | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `gateway-service` | `LoadBalancer` | `3000` | `hardwareguru-gateway:v2` | Punto de entrada único (NestJS) expuesto en `localhost:3000` y productor de eventos Kafka (`builds_guardadas`) |
| `auth-service` | `ClusterIP` | `4000` | `hardwareguru-auth-service:latest` | Autenticación, registro y emisión de JWT (Node.js) |
| `mcp-service` | `ClusterIP` | `3001` | `hardwareguru-mcp-server:latest` | Agente de IA con Gemini y 7 tools (Node.js) |
| `simulador-service` | `ClusterIP` | `8081`, `9090` | `hardwareguru-simulador:latest` | Motor de simulación gRPC + persistencia REST (Java) |
| `catalogo-service` | `ClusterIP` | `50051` | `hardwareguru-catalogo-catalogo:v3` | Catálogo de componentes (precarga automática de 138 piezas vía `initContainer`) y compatibilidad gRPC (Go) |
| `alertas-service` | `ClusterIP` | `8080` | `hardwareguru-alerts-service-alerts-api:latest` | Consumidor de Kafka y servicio de alertas cuando el consumo supera el 85% de la fuente (.NET) |
| `kafka-service` | `ClusterIP` | `29092` | `apache/kafka:3.9.1` | Broker Kafka en modo KRaft para comunicación asíncrona de alertas (`builds_guardadas`) |
| `postgres-service` | `ClusterIP` | `5432` | `postgres:15-alpine` | PostgreSQL con creación automática de `hardwareguru_sim`, `hardwareguru_users`, `hardwareguru_catalogo` y `hardwareguru_alerts` |

---

## 2. Requisitos Previos

* **Docker Desktop** con **Kubernetes activado** (`Settings > Kubernetes > Enable Kubernetes`).
* **`kubectl`** (incluido con Docker Desktop).
* **`helm`** v3 o superior (en Windows: `winget install Helm.Helm`).
* **Git** para inicializar los submódulos.

Verifica que tu entorno esté listo:
```bash
kubectl get nodes
helm version
3. Guía de Despliegue Paso a Paso
Paso 1: Clonar el repositorio e inicializar submódulos
Bash
git clone <url-de-k8s-hardwareguru>
cd k8s-hardwareguru
git submodule update --init --recursive
Paso 2: Construir las imágenes Docker locales
Cada microservicio se construye localmente para que Kubernetes las tome mediante imagePullPolicy: IfNotPresent (las imágenes de postgres y kafka se descargan automáticamente):

Bash
docker build -t hardwareguru-gateway:v2 ./gateway
docker build -t hardwareguru-auth-service:latest ./auth-microservice
docker build -t hardwareguru-mcp-server:latest ./MCP
docker build -t hardwareguru-simulador:latest ./simulador-microservice
docker build -t hardwareguru-catalogo-catalogo:v3 ./catalogo-microservice
docker build -t hardwareguru-alerts-service-alerts-api:latest ./alertas-microservice
Paso 3: Configurar los secretos (secrets.yml)
Edita el archivo k8s/microservice-orchest/templates/secrets.yml y reemplaza "TU_API_KEY_AQUI" por tu clave real de Google Gemini:

YAML
stringData:
  POSTGRES_PASSWORD: "adminpassword"
  JWT_SECRET: "super_secreto_hardwareguru_2026"
  GEMINI_API_KEY: "tu_api_key_real_de_gemini"
Seguridad: Nunca hagas commit ni push de tu GEMINI_API_KEY real al repositorio.

Paso 4: Desplegar con Helm
Bash
cd k8s/microservice-orchest
helm install hardwareguru .
Paso 5: Crear el tópico de Kafka (recomendado al iniciar en limpio)
Aunque Kafka tiene habilitada la autocreación de tópicos al recibir el primer evento, crear builds_guardadas apenas levante el pod evita warnings iniciales en alertas:

Bash
kubectl exec -it deploy/kafka -- /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:29092 --create --if-not-exists --topic builds_guardadas --partitions 1 --replication-factor 1
Paso 6: Verificar el estado del clúster
Bash
# Los 8 pods deben aparecer en estado Running (1/1)
kubectl get pods

# Verificar que gateway-service exponga el puerto 3000
kubectl get services

# Probar el healthcheck del API Gateway
curl http://localhost:3000/api/health
Respuesta esperada:

JSON
{"status":"ok","service":"hardwareguru-api-gateway"}
4. Actualización y Limpieza con Helm
Aplicar cambios tras modificar algún YAML:

Bash
helm upgrade hardwareguru .
Desinstalar todo el despliegue (útil para reiniciar la BD y Kafka desde cero):

Bash
helm uninstall hardwareguru
5. Manejo de Git Submodules
Comandos principales
Agregar un nuevo submódulo (por ejemplo, el Frontend):

Bash
git submodule add <repository_url> <directory_name>
git add .
git commit -m "Add submodule"
git push
Inicializar submódulos al clonar por primera vez:

Bash
git submodule update --init --recursive
Traer los últimos commits de todos los submódulos:

Bash
git submodule update --remote
Regla Importante
Si haces cambios dentro de un submódulo, primero haz commit y push dentro del submódulo y después actualiza la referencia en este repositorio principal (k8s-hardwareguru). Hacerlo al revés puede dejar referencias rotas o conflictos.

6. Comandos Útiles de Kubernetes (kubectl)
Ver pods, deployments y services:

Bash
kubectl get pods
kubectl get deployments
kubectl get services
Ver los logs de un microservicio en tiempo real:

Bash
kubectl logs -l app=gateway -f
kubectl logs -l app=alertas -f
kubectl logs -l app=kafka -f
kubectl logs -l app=catalogo -f
kubectl logs -l app=simulador -f
kubectl logs -l app=mcp-server -f
Inspeccionar detalles o errores de un pod:

Bash
kubectl describe pod <nombre-del-pod>
Reiniciar un pod específico (el Deployment creará uno nuevo automáticamente):

Bash
kubectl delete pod <nombre-del-pod>