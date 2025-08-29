# TryHackmeWriteUp__Boogeyman-1

# 🎭 Boogeyman 1 – TryHackMe Write-up

## 📌 Descripción
Este laboratorio simula un ataque atribuido al grupo emergente **Boogeyman**, el cual comienza con un correo de phishing y avanza hasta la exfiltración de información sensible.  
El objetivo es comprender los **TTPs del adversario**, analizar los artefactos comprometidos y aplicar técnicas de investigación forense.

---

## 🧩 Objetivos del laboratorio
- Analizar el **correo inicial** y sus encabezados para identificar servicios de relay.  
- Examinar el uso de **PowerShell** y artefactos de persistencia.  
- Identificar herramientas externas descargadas por el atacante.  
- Revisar las evidencias de **exfiltración de datos**.  
- Mapear los hallazgos contra **MITRE ATT&CK**.  

---

## 🔎 Flujo del ataque
1. **Entrega inicial (Phishing)**
   - El ataque comenzó con un correo malicioso que incluía un archivo adjunto diseñado para ejecutar comandos en la víctima.
   - El análisis de los encabezados reveló el uso de un servicio de terceros para la retransmisión de correo.

2. **Ejecución de Payload**
   - Mediante un archivo **LNK**, se ejecutaron comandos en PowerShell con parámetros ofuscados.
   - Se descargaron binarios desde dominios controlados por el atacante.

3. **Post-explotación**
   - El atacante utilizó herramientas de reconocimiento como **Seatbelt** para enumerar información del sistema.
   - Se accedieron a bases de datos locales como **Sticky Notes**.

4. **Exfiltración**
   - Finalmente, el atacante realizó la extracción de información sensible mediante **DNS tunneling** usando `nslookup`.

---

## 📡 Evidencias analizadas
- **dump.eml** → Análisis de encabezados y detección del vector inicial.  
- **powershell.json** → Reconstrucción de la actividad en PowerShell (descargas, ejecución de binarios y exfiltración).  
- **capture.pcapng** → Identificación de consultas DNS relacionadas con la infraestructura del atacante.  

---

## 🛠️ Técnicas MITRE ATT&CK observadas
- **T1059.001 – PowerShell**  
- **T1105 – Ingress Tool Transfer**  
- **T1033 – System Owner/User Discovery**  
- **T1083 – File and Directory Discovery**  
- **T1048.003 – Exfiltration Over Alternative Protocol: DNS**

---

## 🚨 Lecciones aprendidas
- La importancia de validar **encabezados de correo** para detectar relay maliciosos.  
- Monitorear y alertar sobre **descargas sospechosas vía PowerShell**.  
- Detectar la ejecución de **herramientas de post-explotación** en endpoints.  
- Supervisar **tráfico DNS anómalo**, que puede ser un canal de exfiltración encubierto.  

---

## 📎 Recursos adicionales
- [MITRE ATT&CK Framework](https://attack.mitre.org/)  
- [TryHackMe – Boogeyman 1](https://tryhackme.com/)  

---

✍️ *Este write-up tiene fines educativos y de concienciación en ciberseguridad. No se incluyen respuestas ni claves del laboratorio.*
