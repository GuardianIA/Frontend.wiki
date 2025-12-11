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

