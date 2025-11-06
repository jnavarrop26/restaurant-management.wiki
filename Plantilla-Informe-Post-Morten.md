# **Proyecto:** Sistema de Gestión de Restaurante (POS - MERN Stack)
  
**Repositorio:** [jnavarrop26/restaurant-management](https://github.com/jnavarrop26/restaurant-management)  
**Fecha del Incidente:** 2025-11-04 09:30 - 11:45 UTC  
**Autor:** Equipo de Desarrollo
**Fecha del Informe:** 2025-11-06  
**Severidad:** Media  
**Estado:** Resuelto

### Titulo:

Fecha Inicio del Evento
Fecha Finalización del Evento

### Resumen:

El 4 de noviembre de 2025, durante el lanzamiento inicial del Sistema POS en producción, se presentó un incidente que afectó el procesamiento de pagos con propinas cuando se aplicaban descuentos simultáneamente. El problema fue detectado 30 minutos después del lanzamiento por el personal del restaurante y se resolvió completamente en 2 horas y 15 minutos. 

### **Impacto:**
- **Duración:** 2 horas y 15 minutos
- **Usuarios afectados:** 8 clientes (aproximadamente 15% de las transacciones en ese período)
- **Pérdida de ingresos:** Ninguna (ajustes manuales realizados)
- **Reputación:** Mínima (incidente interno, clientes no notaron problema)

### Timeline Detallado

| Hora (UTC) | Evento | Actor | Acción |
|------------|--------|-------|--------|
| 09:00 |  Lanzamiento | Equipo DevOps | Deploy a producción completado |
| 09:30 |  Detección | Personal Restaurante | Primera transacción con descuento + propina genera monto incorrecto |
| 09:35 |  Reporte | Gerente Restaurante | Llamada telefónica al equipo de soporte |
| 09:40 |  Investigación | Equipo QA | Reproducción del error en ambiente de staging |
| 09:45 |  Escalación | QA Lead | Confirmación de defecto DEF-023 (conocido) |
| 09:50 |  Mitigación Temporal | Equipo Soporte | Instrucciones al personal: calcular propinas manualmente |
| 10:00 |  Corrección Iniciada | Backend Developer | Inicio del fix en módulo de pagos |
| 10:45 |  Fix Completado | Backend Developer | Commit con corrección, pruebas unitarias pasando |
| 11:00 |  Testing | QA Engineer | Validación del fix en staging |
| 11:15 |  Deploy Hotfix | DevOps | Deploy de versión 1.0.1 a producción |
| 11:30 |  Verificación | QA + Restaurante | Validación en producción con transacción real |
| 11:45 |  Resolución | Incident Manager | Incidente cerrado, monitoreo continuo |

### Fase 1: Detección (09:30 - 09:40)
- **09:30** - Cajero del restaurante procesa pedido #0008 con descuento del 20% y propina del 10%
- **09:31** - Sistema calcula total incorrecto: $90.00 en lugar de $88.00 (+$2.00 de sobrecobro)
- **09:35** - Gerente del restaurante contacta a soporte técnico
- **09:40** - Equipo QA confirma reproducción del error

### Fase 2: Diagnóstico (09:40 - 10:00)
- **09:45** - Identificación: Defecto DEF-023 previamente documentado pero no priorizado
- **09:50** - Root Cause identificado: Cálculo de propina usa `subtotal_original` en lugar de `subtotal_con_descuento`
- **09:55** - Análisis de impacto: 3 transacciones previas afectadas desde el lanzamiento

### Fase 3: Mitigación y Resolución (10:00 - 11:45)
- **10:00** - Implementación del fix en código fuente
- **10:45** - Testing del fix completado
- **11:15** - Deploy de hotfix v1.0.1
- **11:45** - Verificación exitosa, incidente resuelto

---

## 3. Descripción del Problema

### 3.1 Síntomas
- Al aplicar un descuento a una orden y posteriormente agregar una propina porcentual, el sistema calculaba la propina sobre el total original en lugar del total con descuento aplicado.
- Resultado: Sobrecobro de $0.50 a $5.00 dependiendo del monto de la orden.

### 3.2 Causa Raíz

**Archivo:** `backend/controllers/paymentController.js`  
**Función:** `calculateTip()`  
**Línea:** 127

```javascript
//  CÓDIGO INCORRECTO (Versión 1.0.0)
const calculateTip = (order) => {
  const tipAmount = order.subtotal * (order.tipPercentage / 100);
  return tipAmount;
};
```


### Factores que contribuyeron a la interrupción

### Resolución

### Lecciones aprendidas

### Medidas correctivas y/o preventivas

### Equipo de respuesta ante incidentes