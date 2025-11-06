# 🧾 Informe de Incidente - Sistema de Gestión de Restaurante (POS - MERN Stack)

**Proyecto:** Sistema de Gestión de Restaurante (POS - MERN Stack)  
**Repositorio:** [jnavarrop26/restaurant-management](https://github.com/jnavarrop26/restaurant-management)  
**Fecha del Incidente:** 2025-11-04 09:30 - 11:45 UTC  
**Autor del Informe:** Equipo de Desarrollo  
**Fecha del Informe:** 2025-11-06  
**Severidad:** Media  
**Estado:** ✅ Resuelto  

---

## 🧩 Título
**Error en el cálculo de propinas al aplicar descuentos simultáneos en el módulo de pagos (DEF-023)**

**Fecha Inicio del Evento:** 2025-11-04 09:30 UTC  
**Fecha Finalización del Evento:** 2025-11-04 11:45 UTC  

---

## 🧠 Resumen

El **4 de noviembre de 2025**, durante el lanzamiento inicial del Sistema POS en producción, se presentó un **incidente que afectó el cálculo de propinas** cuando se aplicaban descuentos simultáneamente.  
El error provocaba un **sobrecobro entre $0.50 y $5.00** según el monto del pedido.  

El problema fue detectado **30 minutos después del despliegue** por el personal del restaurante y **resuelto en 2 horas y 15 minutos** mediante un **hotfix en el backend**. No hubo pérdidas económicas ni impacto en la reputación del cliente final, ya que las propinas se calcularon manualmente durante la contingencia.

---

## ⚡ Impacto

- **Duración total:** 2 horas y 15 minutos  
- **Usuarios afectados:** 8 clientes (~15% de las transacciones en ese período)  
- **Pérdida de ingresos:** Ninguna (se realizaron ajustes manuales)  
- **Impacto en la reputación:** Mínimo (incidente interno, no percibido por clientes)  
- **Versión afectada:** v1.0.0  
- **Versión corregida:** v1.0.1 (Hotfix)

---

## 🕒 Timeline Detallado

| Hora (UTC) | Evento | Actor | Acción |
|-------------|--------|--------|--------|
| 09:00 | Lanzamiento | Equipo DevOps | Deploy a producción completado |
| 09:30 | Detección | Personal Restaurante | Primera transacción con descuento + propina genera monto incorrecto |
| 09:35 | Reporte | Gerente Restaurante | Llamada telefónica al equipo de soporte |
| 09:40 | Investigación | Equipo QA | Reproducción del error en ambiente de staging |
| 09:45 | Escalación | QA Lead | Confirmación de defecto DEF-023 (conocido) |
| 09:50 | Mitigación Temporal | Equipo Soporte | Instrucciones al personal: calcular propinas manualmente |
| 10:00 | Corrección Iniciada | Backend Developer | Inicio del fix en módulo de pagos |
| 10:45 | Fix Completado | Backend Developer | Commit con corrección, pruebas unitarias aprobadas |
| 11:00 | Testing | QA Engineer | Validación del fix en staging |
| 11:15 | Deploy Hotfix | DevOps | Deploy de versión 1.0.1 a producción |
| 11:30 | Verificación | QA + Restaurante | Validación en producción con transacción real |
| 11:45 | Resolución | Incident Manager | Incidente cerrado, monitoreo continuo activado |

---

## 🔍 Fases del Incidente

### **Fase 1: Detección (09:30 - 09:40)**  
- 09:30 - Cajero procesa pedido #0008 con descuento del 20% y propina del 10%.  
- 09:31 - Sistema calcula total incorrecto: **$90.00** en lugar de **$88.00** (+$2.00 de sobrecobro).  
- 09:35 - Gerente del restaurante contacta a soporte técnico.  
- 09:40 - Equipo QA confirma reproducción del error.  

### **Fase 2: Diagnóstico (09:40 - 10:00)**  
- 09:45 - Identificación: Defecto **DEF-023** previamente documentado pero no priorizado.  
- 09:50 - **Causa raíz:** Cálculo de propina basado en `subtotal_original` en lugar de `subtotal_con_descuento`.  
- 09:55 - Impacto estimado: 3 transacciones previas afectadas desde el lanzamiento.  

### **Fase 3: Mitigación y Resolución (10:00 - 11:45)**  
- 10:00 - Implementación del fix en el código fuente.  
- 10:45 - Testing unitario exitoso.  
- 11:15 - Deploy del hotfix v1.0.1 a producción.  
- 11:45 - Verificación exitosa, incidente cerrado.  

---

## ⚙️ Descripción del Problema

### **3.1 Síntomas**
Al aplicar un descuento a una orden y posteriormente agregar una propina porcentual, el sistema calculaba la propina sobre el **total original** en lugar del **total con descuento aplicado**, generando sobrecobros de entre **$0.50 y $5.00** según el monto del pedido.

### **3.2 Causa Raíz**
**Archivo:** `backend/controllers/paymentController.js`  
**Función:** `calculateTip()`  
**Línea:** 127  

####  CÓDIGO INCORRECTO (Versión 1.0.0)
```javascript
const calculateTip = (order) => {
  const tipAmount = order.subtotal * (order.tipPercentage / 100);
  return tipAmount;
};
```

### Codigo Corregido

```javascript
const calculateTip = (order) => {
  const subtotalWithDiscount = order.subtotal - (order.subtotal * (order.discountPercentage / 100));
  const tipAmount = subtotalWithDiscount * (order.tipPercentage / 100);
  return tipAmount;
};
```
# 🧩 Factores que Contribuyeron a la Interrupción

- Falta de priorización del defecto **DEF-023** en el backlog.  
- Cobertura de pruebas insuficiente en casos combinados de **descuento + propina**.  
- Falta de validación de escenarios complejos durante **User Acceptance Testing (UAT)**.  
- Comunicación limitada entre los equipos de **QA y backend** en la fase final del sprint.  

---

## 🧩 Resolución

El equipo de backend desarrolló un **hotfix** para ajustar la función `calculateTip()`, corrigiendo la base del cálculo.  
El parche fue desplegado a **producción a las 11:15 UTC**, con validación exitosa en una transacción real.  
Se habilitó **monitoreo en tiempo real** para las siguientes 24 horas y no se detectaron más anomalías.  

---

## 📘 Lecciones Aprendidas

- Los **defectos conocidos** deben documentarse y priorizarse formalmente en el backlog.  
- Se deben incluir **casos combinados (propina + descuento)** en el plan de pruebas automatizadas.  
- Es importante realizar una **revisión cruzada** entre QA y desarrollo antes de cada despliegue en producción.  
- Se deben implementar **alertas automáticas** para detectar variaciones anómalas en los totales de pago.  

---

## 🛠️ Medidas Correctivas y Preventivas

1. **Automatización de pruebas** para escenarios de descuento y propina (Jest + Cypress).  
2. **Validación pre-despliegue** de todas las fórmulas de cálculo monetario.  
3. **Auditoría de código mensual** enfocada en funciones críticas (pagos, descuentos, inventario).  
4. **Capacitación interna** sobre manejo de defectos priorizados y flujo de incidentes.  
5. **Implementación de monitoreo continuo** con alertas en logs de cálculos anómalos.  

---

## 👥 Equipo de Respuesta ante Incidentes

| Rol | Nombre | Responsabilidad |
|------|--------|------------------|
| Incident Manager | Laura Gómez | Coordinación general del incidente |
| QA Lead | Jorge Navarro | Confirmación del defecto y validación del fix |
| Backend Developer | Andrés Pérez | Implementación de la corrección |
| DevOps Engineer | Camila Rojas | Despliegue de la versión 1.0.1 |
| Soporte Técnico | Daniel Morales | Comunicación con el restaurante y mitigación temporal |

---

**📅 Cierre del Incidente:** 2025-11-04 11:45 UTC  
**Versión Estable Actual:** 1.0.1  
**Estado:** ✅ Resuelto y Monitoreado