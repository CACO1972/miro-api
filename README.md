# 🚀 Clínica Miró - Backend API (Vercel)

Backend proxy para conectar la web con Dentalink.

## ✅ Datos Confirmados

| Variable | Valor |
|----------|-------|
| `DENTALINK_TOKEN` | (en secrets) |
| `DENTALINK_SUCURSAL_ID` | `1` |
| `DENTALINK_DENTISTA_ID` | `17` |

---

## 📦 Deploy en Vercel (5 minutos)

### Opción A: Desde GitHub (Recomendado)

1. **Sube este código a un repo de GitHub**
   ```bash
   git init
   git add .
   git commit -m "Backend API Clínica Miró"
   git remote add origin https://github.com/TU_USUARIO/miro-api.git
   git push -u origin main
   ```

2. **Ve a [vercel.com](https://vercel.com)** y haz login con GitHub

3. **Importa el repositorio**
   - Click "Add New Project"
   - Selecciona tu repo `miro-api`

4. **Configura las Variables de Entorno**
   En la sección "Environment Variables", agrega:
   
   | Name | Value |
   |------|-------|
   | `DENTALINK_TOKEN` | `b62jF73qEj9qK6hyoMIKOGBBa9Arcixz7REkImdq.aM8bZGJArYH17noW0SMZ4DDpDUvHytNJryko90fZ` |
   | `DENTALINK_SUCURSAL_ID` | `1` |
   | `DENTALINK_DENTISTA_ID` | `17` |

5. **Click "Deploy"**

Tu API estará en: `https://miro-api.vercel.app`

---

### Opción B: Desde Terminal

```bash
# Instalar Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel

# Agregar secrets
vercel env add DENTALINK_TOKEN
vercel env add DENTALINK_SUCURSAL_ID
vercel env add DENTALINK_DENTISTA_ID

# Deploy a producción
vercel --prod
```

---

## 📡 Endpoints Disponibles

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| POST | `/api/login` | Login por RUT |
| POST | `/api/pacientes` | Crear paciente |
| GET | `/api/pacientes/buscar?rut=XXX` | Buscar por RUT |
| GET | `/api/pacientes/[id]` | Ver ficha |
| GET | `/api/pacientes/[id]/citas` | Ver citas |
| GET | `/api/pacientes/[id]/pagos` | Ver pagos |

---

## 🧪 Probar Endpoints

```bash
# Health check
curl https://tu-proyecto.vercel.app/api/health

# Login
curl -X POST https://tu-proyecto.vercel.app/api/login \
  -H "Content-Type: application/json" \
  -d '{"rut":"17190250-9"}'

# Buscar paciente
curl "https://tu-proyecto.vercel.app/api/pacientes/buscar?rut=17190250-9"
```

---

## 🔗 Conectar la Web

Una vez deployado, actualiza en la web:

```javascript
const API_URL = 'https://tu-proyecto.vercel.app';
```

---

## 🆓 Plan Gratuito Vercel

- 100 GB bandwidth/mes
- Serverless functions ilimitadas
- Deploy automático con cada push
- SSL incluido
- Sin límite de proyectos
