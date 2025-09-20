# 📋 Documentación del Sistema de Tickets CIAP UCAB

## 🎯 Resumen

Sistema de formulario de contacto que crea tickets automáticamente en Zendesk usando las credenciales reales de CIAP UCAB.

## 🗂️ Estructura de Archivos

```
replica_ciap/
├── index.html          # Página principal con formulario
├── config.js           # ⚠️ CREDENCIALES (NO SUBIR A GIT)
├── style.css           # Estilos del sitio
├── .gitignore          # Protección de archivos sensibles
└── cached_assets_used/ # Imágenes y recursos
```

## 🔐 Credenciales Configuradas

### Zendesk API

- **Subdominio**: `ciapucab1754581857`
- **Email**: `zendesk@ucab.edu.ve`
- **Token**: `LHQg31oLF7K39tdUFeTZ2J3yNdqFPR8IXY0M4dEM`
- **URL API**: `https://ciapucab1754581857.zendesk.com/api/v2/tickets.json`

## 🚀 Funcionalidades Implementadas

### ✅ Crear Tickets

- Envío directo a API de Zendesk
- Validación de datos completa
- Manejo de errores específicos
- Fallback a email si falla

### ✅ Validación de Archivos

- Tamaño máximo: 10MB
- Tipos permitidos: PDF, JPG, PNG, DOC, DOCX
- Solo 1 archivo por consulta

### ✅ Seguridad

- Credenciales en archivo separado
- .gitignore para proteger datos sensibles
- Autenticación Basic Auth con token

### ✅ UX/UI

- Modal responsive
- Mensajes de estado detallados
- Validación en tiempo real
- Cierre automático tras éxito

## 📧 Estructura del Ticket

Según la documentación oficial de Zendesk, cada ticket incluye:

```json
{
  "ticket": {
    "subject": "Asunto de la consulta",
    "comment": {
      "body": "Mensaje formateado con datos del usuario",
      "public": true
    },
    "requester": {
      "name": "Nombre del usuario",
      "email": "email@usuario.com",
      "locale": "es"
    },
    "type": "question",
    "priority": "normal",
    "status": "new",
    "tags": ["sitio_web", "ciap", "ucab", "formulario_contacto"],
    "via": {
      "channel": "web",
      "source": {
        "from": "sitio_web_ciap",
        "to": "soporte"
      }
    }
  }
}
```

## 🔧 Funciones Principales

### `createZendeskTicket(formData)`

- Crea ticket en Zendesk usando API oficial
- Maneja errores HTTP específicos (401, 403, 422, 429)
- Retorna objeto con información del ticket creado

### `testZendeskConnection()`

- Verifica credenciales y conexión
- Se ejecuta automáticamente al cargar la página
- Útil para debugging

## 🧪 Cómo Probar

1. **Abrir** `index.html` en navegador
2. **Revisar consola** (F12) para ver verificación de conexión
3. **Completar formulario** con datos reales
4. **Enviar** y verificar ticket en panel Zendesk

### Mensajes de Consola Esperados:

```
✅ Formulario personalizado de CIAP inicializado
🔍 Verificando conexión con Zendesk...
✅ Zendesk conectado correctamente
🚀 Enviando consulta a Zendesk...
✅ Ticket creado exitosamente: {id: 123, url: "...", status: "new"}
```

## 🚨 Manejo de Errores

### Errores HTTP Comunes:

- **401**: Credenciales incorrectas
- **403**: Sin permisos para crear tickets
- **422**: Datos del ticket inválidos
- **429**: Límite de API excedido

### Fallbacks Automáticos:

1. **Error de Zendesk** → Abrir cliente de email
2. **Error de conexión** → Mostrar mensaje de reintento
3. **Error desconocido** → Contacto directo

## 📊 Información del Ticket Creado

Cuando se crea exitosamente, se muestra:

- Número de ticket (#123456)
- Estado (new, open, etc.)
- Prioridad (normal, high, etc.)
- Confirmación de email al usuario

## 🔒 Seguridad y Mantenimiento

### ⚠️ IMPORTANTE:

- **NUNCA** subir `config.js` a repositorio público
- Rotar token de API periódicamente
- Verificar permisos del usuario de API
- Monitorear límites de uso de API

### Archivos protegidos por .gitignore:

```
config.js
.env
.env.local
*.log
credentials.json
```

## 📈 Métricas y Monitoreo

- Los tickets se crean en tiempo real
- Logs detallados en consola del navegador
- Notificaciones automáticas por email
- Panel de Zendesk para gestión completa

## 🆘 Solución de Problemas

### Ticket no se crea:

1. Verificar credenciales en `config.js`
2. Revisar consola para errores
3. Confirmar permisos del usuario API
4. Verificar límites de API

### Error de autenticación:

1. Regenerar token en Admin Center
2. Verificar formato: `email/token:token`
3. Confirmar que el usuario tiene rol de agente

### Error de conexión:

1. Verificar URL del subdominio
2. Revisar firewall/proxy
3. Confirmar que Zendesk está accesible

## 📞 Soporte

Para problemas técnicos:

- **Email**: soporte@ciap.ucab.edu.ve
- **Panel Zendesk**: https://ciapucab1754581857.zendesk.com
- **API Docs**: https://developer.zendesk.com/api-reference/
