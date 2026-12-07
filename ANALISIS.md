# Análisis Arquitectónico - CloudNotas

## 1. Modelos de Servicio (IaaS, PaaS, SaaS)
* **Instalando Node.js y MongoDB manualmente en una VM Linux:** Corresponde a **IaaS (Infrastructure as a Service)**. Asumes la gestión y seguridad del sistema operativo, parches, firewall, instalación y mantenimiento de Node.js y MongoDB, respaldos y escalado de la instancia. El proveedor solo administra la infraestructura base (cómputo, red y almacenamiento).
* **Subiendo solo el código a una plataforma administrada:** Corresponde a **PaaS (Platform as a Service)**. El proveedor gestiona el sistema operativo, entorno de ejecución/servidor web, actualizaciones y parte del escalado, mientras tú te enfocas en el código y su configuración.

## 2. Modelo de Despliegue
* Publicar la aplicación en **Microsoft Azure o AWS** para acceder desde cualquier lugar corresponde a **Nube Pública**. La infraestructura pertenece y es operada por un proveedor externo y es compartida multi-tenant (con aislamiento lógico/de virtualización), accesible por Internet bajo demanda.

## 3. Almacenamiento en la Nube para PDFs e Imágenes de Apuntes
* Recomendaría **almacenamiento de objetos** (como **Azure Blob Storage**). Los PDFs e imágenes son archivos binarios no estructurados que no requieren un sistema de archivos compartido ni discos de bloque. El almacenamiento de objetos ofrece alta escalabilidad, bajo costo, acceso por URL/HTTP y metadatos.

## 4. Redes Seguras y Microservicios
* Mantener la base de datos en una **red privada interna** sin exponer su puerto (como el `27017`) directamente a Internet reduce la superficie de ataque. Evita escaneos públicos, intentos de intrusión o ataques directos al motor de base de datos, permitiendo que solo servicios autorizados (como `app-notas` en la misma red interna) se conecten.