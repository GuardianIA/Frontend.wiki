# 📌 Estructura de Desglose del Trabajo (WBS) – GuardianIA  

---

## 1️⃣ Gestión del Proyecto  

### 1.1 Planificación  
- **1.1.1** Definir alcance del sistema GuardianIA  
- **1.1.2** Elaborar cronograma de 9 semanas  
- **1.1.3** Asignación de roles y responsabilidades  

### 1.2 Seguimiento y Control  
- **1.2.1** Reuniones de avance semanales  
- **1.2.2** Control de calidad de entregables  
- **1.2.3** Gestión de cambios en GitHub Projects  

### 1.3 Cierre del Proyecto  
- **1.3.1** Informe final de resultados  
- **1.3.2** Retrospectiva y lecciones aprendidas  
- **1.3.3** Cierre administrativo y entrega oficial  

---

## 2️⃣ Desarrollo de Microservicios  

### 2.1 Auth-Service  
- **2.1.1** Registro de usuarios con ID de Telegram *(RF1)*  
- **2.1.2** Generación y validación de JWT *(RF2)*  

### 2.2 Face-Recognition-Service  
- **2.2.1** Registro de rostros autorizados *(RF3)*  
- **2.2.2** Detección de visitantes desconocidos *(RF4)*  

### 2.3 Object-Detection-Service  
- **2.3.1** Entrenamiento de modelos de detección *(RF5)*  
- **2.3.2** Identificación de armas, mochilas y máscaras  

### 2.4 Voice-SOS-Service  
- **2.4.1** Procesamiento de audio en tiempo real *(RF6)*  
- **2.4.2** Detección de palabras clave SOS  

### 2.5 Telegram-Bot-Service  
- **2.5.1** Envío de alertas con texto, imágenes y ubicación *(RF8, RF9)*  
- **2.5.2** Recepción de comandos `/resolver` *(RF9)*  
- **2.5.3** Detección de mensajes de texto SOS *(RF7)*  

### 2.6 Scraper-Service  
- **2.6.1** Extracción de noticias de seguridad *(RF10)*  
- **2.6.2** Filtrado por palabras clave y envío a Alert-Service  

### 2.7 Alert-Service  
- **2.7.1** Orquestación de alertas en tiempo real  
- **2.7.2** Integración con Telegram y dashboard  

---

## 3️⃣ Desarrollo del Dashboard  

### 3.1 Interfaz de Administración  
- **3.1.1** Login con JWT *(RF2)*  
- **3.1.2** Visualización de alertas en tiempo real *(RF11)*  
- **3.1.3** Filtros de búsqueda (fecha, tipo de evento, usuario)  

### 3.2 Reportes  
- **3.2.1** Exportación de reportes PDF *(RF12)*  
- **3.2.2** Descarga e historial de reportes  

### 3.3 Diseño Responsive *(RNF8)*  
- **3.3.1** Compatibilidad con navegadores principales  
- **3.3.2** Versión móvil optimizada  

---

## 4️⃣ Infraestructura y DevOps  

### 4.1 Contenerización  
- **4.1.1** Dockerización de microservicios  
- **4.1.2** Orquestación con Kubernetes  

### 4.2 Infraestructura en la Nube  
- **4.2.1** Configuración de base de datos *(RDS/CloudSQL)*  
- **4.2.2** Almacenamiento de imágenes y eventos *(S3/Cloud Storage)*  
- **4.2.3** Balanceador de carga y escalado automático *(RNF6)*  

### 4.3 Seguridad  
- **4.3.1** Configuración de certificados HTTPS *(RNF3)*  
- **4.3.2** Cifrado de datos biométricos *(RNF4)*  
- **4.3.3** Auditoría de seguridad OWASP *(RNF10)*  

---

## 5️⃣ Calidad y Pruebas  

### 5.1 Pruebas Funcionales  
- **5.1.1** Validación de requisitos funcionales *(RF1–RF12)*  

### 5.2 Pruebas de Rendimiento  
- **5.2.1** Latencia ≤ 3 segundos *(RNF1)*  
- **5.2.2** Respuesta del bot en < 2 segundos *(RNF7)*  

### 5.3 Pruebas de Disponibilidad  
- **5.3.1** Uptime ≥ 95% *(RNF2)*  
- **5.3.2** Escalabilidad con ≥ 10 cámaras *(RNF6)*  

### 5.4 Pruebas de Usabilidad  
- **5.4.1** Dashboard responsive en móviles y navegadores *(RNF8)*  

### 5.5 Pruebas de Seguridad  
- **5.5.1** Comunicación segura HTTPS *(RNF3)*  
- **5.5.2** Revisión de cifrado de datos *(RNF4)*  
- **5.5.3** Cumplimiento legal *(RNF5)*  

---

## 6️⃣ Entrega y Cierre  

### 6.1 Documentación Final  
- **6.1.1** Documentación técnica de microservicios  
- **6.1.2** Manual de usuario del dashboard y bot  

### 6.2 Entrega Final  
- **6.2.1** Despliegue estable en nube  
- **6.2.2** Demostración del sistema  

### 6.3 Retrospectiva  
- **6.3.1** Lecciones aprendidas  
- **6.3.2** Recomendaciones de mejora futura  
