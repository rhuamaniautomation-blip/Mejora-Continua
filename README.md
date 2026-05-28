# 🏭 Sistema de Gestion Documental - Streamlit Cloud v3.0

## 🌐 Ejecucion Web Online

Este software esta optimizado para ejecutarse en **Streamlit Cloud** o cualquier servidor web.

### 🚀 Inicio Rapido

```bash
# Instalar dependencias
pip install -r requirements.txt

# Ejecutar localmente
streamlit run app.py

# O desplegar en Streamlit Cloud (gratis)
# 1. Subir a GitHub
# 2. Conectar en https://streamlit.io/cloud
# 3. Cualquier usuario con el enlace puede acceder
```

### 📋 Primeros Pasos (IMPORTANTE)

1. **Abrir Configuracion > Templates**
2. **Subir los 3 templates oficiales** de su empresa:
   - `MOCXXXXXX - Modelo MoC.pptx` → Template MoC
   - `A3_Modelo.docx` → Template A3
   - `Simple Kaizen_Modelo.pptx` → Template Kaizen
3. **Ir a Configuracion > API Gemini** (opcional pero recomendado)
   - Obtener API Key en https://aistudio.google.com/
   - Pegarla en el campo correspondiente
   - Seleccionar modelo (3.1 Pro recomendado)
4. **Guardar backup** en Configuracion > Backup para no perder datos

### 💾 Persistencia de Datos

En Streamlit Cloud los datos se pierden al reiniciar. Para mantener su configuracion:
- Use **Configuracion > Backup > Exportar todo**
- Guarde el archivo JSON en su computadora
- Al reiniciar, use **Importar** para restaurar

### ✨ Caracteristicas
- ✅ Corrector ortografico automatico con IA
- ✅ Generacion completa de documentos con Gemini
- ✅ Seleccion de modelo (Flash-Lite / Flash / Pro)
- ✅ Traduccion al ingles para MoC
- ✅ Imagenes con numeracion correlativa
- ✅ Numeros correlativos automaticos
- ✅ Exportacion Word/PowerPoint + PDF
- ✅ Historial completo con backup
- ✅ Branding CAVA - Roger Huamani

---
**CAVA** - Especialistas en Robotica y Automatizacion
**Diseñado por:** Roger Huamani | v3.0.0 | Mayo 2026
