# 📊 Sistema de Monitoreo con Prometheus y Grafana

## 📌 Descripción

Este proyecto implementa un sistema básico de monitoreo utilizando contenedores Docker.

Se utilizan las siguientes herramientas:

* Prometheus: Recolección de métricas
* Grafana: Visualización de datos
* Node Exporter: Métricas del sistema (CPU, memoria, etc.)

---

## ⚙️ Tecnologías utilizadas

* Docker
* Docker Compose

---

## 🚀 Ejecución del proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/TU-USUARIO/monitoreo.git
cd monitoreo
```

2. Levantar los contenedores:

```bash
docker-compose up -d
```

3. Acceder a los servicios:

* Prometheus: http://localhost:9090
* Grafana: http://localhost:3000

Credenciales Grafana:

* Usuario: admin
* Contraseña: admin

---

## 🔌 Configuración de Grafana

* Tipo: Prometheus
* URL: http://prometheus:9090

---

## 📊 Métricas utilizadas

* node_cpu_seconds_total
* node_memory_Active_bytes

---

## 📸 Evidencias

Las capturas del funcionamiento se encuentran en la carpeta `/evidencias`.

---

## ✅ Resultado

Se logró implementar un sistema funcional de monitoreo que permite visualizar métricas en tiempo real del sistema.

---
