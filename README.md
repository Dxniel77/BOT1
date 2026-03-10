# MailBot EOS Community v4

## Archivos incluidos

| Archivo | Descripción |
|---------|-------------|
| `index.html` | El bot principal — ábrelo en el navegador |
| `api/send.js` | Servidor que envía los emails (va en Vercel) |
| `vercel.json` | Configuración de Vercel |
| `package.json` | Configuración de Node.js |
| `email-inactivos-oscuro.html` | Template email — header negro, 3 puntos, quote |
| `email-inactivos-moderno.html` | Template email — headline impacto, números, 2 CTAs |
| `email-activos-motivacion.html` | Template email — seguimiento semanal para activos |

## Cómo subir a GitHub

1. Ve a github.com → New repository → nombre: `correos-eos` → Public
2. Sube TODOS estos archivos (respetando la carpeta `api/`)
3. Commit changes

## Variables en Vercel (Settings → Environment Variables del PROYECTO)

```
RESEND_API_KEY   =  re_xxxxxxxxxxxxxxxxxxxx
FROM_EMAIL       =  EOS Community <onboarding@resend.dev>
```

## Cómo usar los templates de email

1. Abre el archivo HTML del template
2. Selecciona todo (Ctrl+A) → Copia (Ctrl+C)
3. En el bot → Campaña → tab HTML → Pega
4. El {{nombre}} se reemplaza automáticamente por cada contacto
