# 📎 Documentación: Archivos Adjuntos en Zendesk

## 🎯 **Funcionalidad Implementada**

El sistema ahora **maneja archivos adjuntos** correctamente siguiendo la API oficial de Zendesk.

## 🔄 **Flujo de Archivos Adjuntos**

### 1. **Selección del Archivo**

```html
<input
  type="file"
  id="contact-file"
  name="attachment"
  accept=".pdf,.jpg,.jpeg,.png,.doc,.docx"
/>
```

### 2. **Validación en Cliente**

- **Tamaño máximo**: 10MB
- **Tipos permitidos**: PDF, JPG, PNG, DOC, DOCX
- **Cantidad**: 1 archivo por consulta

### 3. **Proceso de Subida**

```javascript
// 1. Subir archivo a Zendesk
uploadToken = await uploadFileToZendesk(formData.file);

// 2. Crear ticket con archivo adjunto
ticket.comment.uploads = [uploadToken];
```

## 🚀 **API de Zendesk para Archivos**

### **Endpoint de Subida**

```
POST /api/v2/uploads.json?filename={filename}
Content-Type: multipart/form-data
Authorization: Basic {credentials}

Body: FormData con el archivo
```

### **Respuesta de Subida**

```json
{
  "upload": {
    "token": "abc123...",
    "attachments": [
      {
        "id": 12345,
        "filename": "documento.pdf",
        "content_type": "application/pdf",
        "size": 54321
      }
    ]
  }
}
```

### **Integración con Ticket**

```json
{
  "ticket": {
    "comment": {
      "body": "Mensaje del usuario",
      "uploads": ["abc123..."] // Token del archivo subido
    }
  }
}
```

## 🔧 **Implementación Técnica**

### **Función uploadFileToZendesk()**

```javascript
async function uploadFileToZendesk(file) {
  // 1. Crear FormData
  const uploadData = new FormData();
  uploadData.append("uploaded_data", file);

  // 2. Subir a Zendesk
  const response = await fetch(uploadUrl, {
    method: "POST",
    headers: { Authorization: "Basic ..." },
    body: uploadData,
  });

  // 3. Retornar token
  return result.upload.token;
}
```

### **Integración en createZendeskTicket()**

```javascript
// 1. Subir archivo primero
let uploadToken = null;
if (formData.file) {
  uploadToken = await uploadFileToZendesk(formData.file);
}

// 2. Incluir en comentario
comment: {
  body: "...",
  uploads: uploadToken ? [uploadToken] : []
}
```

## 🎨 **Experiencia de Usuario**

### **Estados Visuales**

- **Sin archivo**: `🚀 Enviando consulta a Zendesk...`
- **Con archivo**: `🚀 Subiendo archivo y enviando consulta a Zendesk...`

### **Mensaje de Éxito**

```
✅ ¡Consulta enviada exitosamente!

📋 Detalles del ticket:
• Número: #12345
• Estado: new
• Prioridad: normal
📎 Archivo: documento.pdf

📧 Recibirás confirmación por email.
```

## 🚨 **Manejo de Errores**

### **Error de Subida de Archivo**

- Si falla la subida → Crear ticket sin adjunto
- Log del error en consola
- Continuar con proceso normal

### **Error CORS con Archivo**

- El archivo se sube antes del error CORS
- CORS solo afecta la respuesta, no la subida
- Usuario ve confirmación de archivo adjunto

## 🧪 **Cómo Probar**

### **Archivo de Prueba (test-zendesk.html)**

1. Abrir `test-zendesk.html`
2. Seleccionar archivo de prueba
3. Completar formulario
4. Enviar y verificar en consola

### **Formulario Principal (index.html)**

1. Hacer clic en "Contáctanos"
2. Adjuntar archivo (.pdf, .jpg, .png, .doc, .docx)
3. Completar formulario
4. Enviar consulta

## 📊 **Validaciones Implementadas**

### **En el Cliente (JavaScript)**

```javascript
// Tamaño máximo
if (file.size > 10 * 1024 * 1024) {
  alert("Archivo demasiado grande. Máximo 10MB.");
  return;
}

// Tipos permitidos
const allowedTypes = [
  "application/pdf",
  "image/jpeg",
  "image/png",
  "image/jpg",
  "application/msword",
  "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
];
```

### **En el Servidor (Zendesk)**

- Zendesk valida tipos y tamaños automáticamente
- Escaneo de virus incluido
- Conversión automática de formatos si es necesario

## 🔒 **Seguridad**

### **Validación de Tipos**

- Solo tipos específicos permitidos
- Verificación en cliente y servidor
- Zendesk incluye escaneo de malware

### **Limitaciones de Tamaño**

- **Cliente**: 10MB máximo
- **Zendesk**: 20MB límite del servidor
- **Recomendado**: Mantener bajo 5MB para mejor UX

## 📈 **Información en Ticket**

Los archivos adjuntos aparecen en el ticket de Zendesk como:

- **Adjunto descargable** para agentes
- **Información en el comentario** con nombre y tamaño
- **Historial de archivos** en la timeline del ticket

## 🎯 **Próximas Mejoras Posibles**

1. **Múltiples archivos** (modificar límite a 3-5 archivos)
2. **Preview de imágenes** antes de enviar
3. **Drag & drop** para mejor UX
4. **Compresión automática** para archivos grandes
5. **Progress bar** para archivos grandes

---

## ✅ **Estado Actual: FUNCIONANDO**

Los archivos adjuntos ahora se envían correctamente a Zendesk y aparecen en los tickets creados. 🎉
