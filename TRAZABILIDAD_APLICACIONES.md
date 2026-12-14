# Trazabilidad de aplicaciones — Kenzo Jeans

> Documento inicial editable generado a partir del inventario público y autorizado visible en GitHub.

## 1. Alcance y estado del inventario

**Fecha de corte:** 2026-12-14

**Fuentes verificadas:**
- Perfil/organización `KenzoJeans` en GitHub.
- Contenido de la rama predeterminada de los repositorios clonables.
- Archivos `README.md`, `requirements.txt`, código Python, configuración de Streamlit y GitHub Actions cuando existían.

**Clasificación:**
- Esta copia pública incluye los repositorios públicos visibles.
- La ficha de cualquier proyecto privado se omite para no divulgar información de repositorios con acceso restringido.
- El repositorio `Infografia` está vacío.
- El alcance no confirma propietario operativo, URL desplegada, entorno productivo ni responsables de negocio.

## 2. Resumen ejecutivo

El parque de aplicaciones identificado está construido principalmente con **Python y Streamlit**. Predomina el uso de hojas de cálculo de Google como fuente de datos o almacenamiento; varios proyectos incorporan Supabase, Apps Script, reportes PDF/Excel y servicios externos. Existen patrones de solución repetidos, pero también configuraciones dispersas y varios datos operativos codificados directamente en el código.

## 3. Inventario general

| Aplicación | Repositorio | Lenguaje | Estado | Fuente principal | Visibilidad |
|---|---|---|---|---|---|
| Control de inventario del centro de acopio. | [Centro-de-acopio](https://github.com/KenzoJeans/Centro-de-acopio) | Python | Activo | Google Sheets/Drive | Público |
| Gestión integral de parámetros, mantenimiento y reportes de la PTAR. | [CONTROL-DE-LA-PLANTA-DE-TRATAMIENTO](https://github.com/KenzoJeans/CONTROL-DE-LA-PLANTA-DE-TRATAMIENTO) | Python | Activo | Google Sheets/Drive | Público |
| Control y seguimiento de parámetros de caldera e ISO 50001. | [Control_caldera](https://github.com/KenzoJeans/Control_caldera) | Python | Activo | Supabase | Público |
| Entrega e inspección de elementos de protección personal. | [Entrega-EPP-S](https://github.com/KenzoJeans/Entrega-EPP-S) | Python | Activo | Supabase | Público |
| Firma y seguimiento digital del flujo de contratación. | [FIRMAS-DE-CONTRATO](https://github.com/KenzoJeans/FIRMAS-DE-CONTRATO) | Python | Activo | Supabase | Público |
| Inspección de vehículos para manejo de residuos RESPEL. | [FORMULARIO-DE-INSPECCION-DE-VEHICULOS-RESPEL](https://github.com/KenzoJeans/FORMULARIO-DE-INSPECCION-DE-VEHICULOS-RESPEL) | Python | Activo | Supabase | Público |
| Dashboard de demostración para datos de GDP. | [gdp-dashboard](https://github.com/KenzoJeans/gdp-dashboard) | Python | Activo | CSV/Excel | Público |
| Repositorio sin contenido versionado; requiere definición de su finalidad. | [Infografia](https://github.com/KenzoJeans/Infografia) | Sin código | Activo | Por confirmar | Público |
| Reporte y consulta de mantenimiento. | [Mantenimiento](https://github.com/KenzoJeans/Mantenimiento) | Python | Activo | Google Sheets/Drive | Público |
| Seguimiento de mantenimiento y estado de montacargas. | [MANTENIMIENTO-DE-MONTACARGAS](https://github.com/KenzoJeans/MANTENIMIENTO-DE-MONTACARGAS) | Python | Activo | Google Sheets/Drive | Público |
| Consulta de compatibilidad química y manejo seguro de sustancias. | [Matriz-de-compatibilidad](https://github.com/KenzoJeans/Matriz-de-compatibilidad) | Python | Activo | Google Sheets/Drive | Público |
| Dashboard de campañas ambientales e impacto ambiental. | [MONITOREO-DE-CAMPA-AS-AMBIENTALES](https://github.com/KenzoJeans/MONITOREO-DE-CAMPA-AS-AMBIENTALES) | Python | Activo | Google Sheets/Drive | Público |
| Consulta y monitoreo de hojas de seguridad química (SGA). | [MONITOREO-DE-HOJAS-DE-SEGURIDAD](https://github.com/KenzoJeans/MONITOREO-DE-HOJAS-DE-SEGURIDAD) | Python | Activo | Google Sheets/Drive | Público |
| Monitoreo de iluminación y cumplimiento en áreas de trabajo. | [MONITOREO-DE-ILUMINACION-EN-AREAS-DE-TRABAJO](https://github.com/KenzoJeans/MONITOREO-DE-ILUMINACION-EN-AREAS-DE-TRABAJO) | Python | Activo | Google Sheets/Drive | Público |
| Asistente de voz y reporte de mantenimiento en tintorería. | [Reporte-de-mantenimiento-tintorer-a](https://github.com/KenzoJeans/Reporte-de-mantenimiento-tintorer-a) | Python | Activo | Por confirmar | Público |
| Control de mantenimiento de equipos de hardware y software. | [SOPORTE-DE-EQUIPOS-SISTEMAS](https://github.com/KenzoJeans/SOPORTE-DE-EQUIPOS-SISTEMAS) | Python | Activo | Google Sheets/Drive | Público |
| Ficha técnica, recorridos 3D y evaluación de conocimiento de la PTAR. | [VISITA-TECNICA-UNIVERSIDAD-CENTRAL](https://github.com/KenzoJeans/VISITA-TECNICA-UNIVERSIDAD-CENTRAL) | Python | Activo | Por confirmar | Público |

## 4. Ficha de cada aplicación

### Centro-de-acopio

- **URL:** https://github.com/KenzoJeans/Centro-de-acopio
- **Propósito:** Control de inventario del centro de acopio.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-08-11T12:34:17Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, pandas, plotly, starlette<0.39.0.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### CONTROL-DE-LA-PLANTA-DE-TRATAMIENTO

- **URL:** https://github.com/KenzoJeans/CONTROL-DE-LA-PLANTA-DE-TRATAMIENTO
- **Propósito:** Gestión integral de parámetros, mantenimiento y reportes de la PTAR.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-12-04T19:53:55Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, st-gsheets-connection, pandas, plotly, streamlit-plotly-events, fpdf, kaleido, numpy, reportlab, matplotlib, starlette<0.39.0.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** Sí: reporte_mensual.yml
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### Control_caldera

- **URL:** https://github.com/KenzoJeans/Control_caldera
- **Propósito:** Control y seguimiento de parámetros de caldera e ISO 50001.
- **Descripción del repositorio:** Dashboard para el control de parámetros de caldera, alineado con el seguimiento de ENPI's relacionados a ISO 50001.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-10-23T14:47:11Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, pandas, plotly, sqlalchemy, psycopg2-binary.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### Entrega-EPP-S

- **URL:** https://github.com/KenzoJeans/Entrega-EPP-S
- **Propósito:** Entrega e inspección de elementos de protección personal.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-24T13:08:21Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, supabase, pandas, pillow, streamlit-drawable-canvas-fix, fpdf2, xlsxwriter, plotly.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### FIRMAS-DE-CONTRATO

- **URL:** https://github.com/KenzoJeans/FIRMAS-DE-CONTRATO
- **Propósito:** Firma y seguimiento digital del flujo de contratación.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-11T14:56:16Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, supabase, streamlit-drawable-canvas, Pillow.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### FORMULARIO-DE-INSPECCION-DE-VEHICULOS-RESPEL

- **URL:** https://github.com/KenzoJeans/FORMULARIO-DE-INSPECCION-DE-VEHICULOS-RESPEL
- **Propósito:** Inspección de vehículos para manejo de residuos RESPEL.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-11T12:38:32Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, supabase, streamlit-drawable-canvas, pillow, numpy, streamlit-drawable-canvas[image].
- **Secretos/configuración sensible:** Sí, requiere `.streamlit/secrets.toml` o Secrets de Streamlit Cloud.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### gdp-dashboard

- **URL:** https://github.com/KenzoJeans/gdp-dashboard
- **Propósito:** Dashboard de demostración para datos de GDP.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-04-07T15:51:33Z
- **Ejecución local:** `streamlit run streamlit_app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, pandas.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### Infografia

- **URL:** https://github.com/KenzoJeans/Infografia
- **Propósito:** Repositorio sin contenido versionado; requiere definición de su finalidad.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** No identificado
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-09-17T20:53:57Z
- **Ejecución local:** `streamlit run Por confirmar`
- **Dependencias declaradas:** Vacío/no disponible
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### Mantenimiento

- **URL:** https://github.com/KenzoJeans/Mantenimiento
- **Propósito:** Reporte y consulta de mantenimiento.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-09-25T19:47:03Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, requests, gspread, google-auth.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### MANTENIMIENTO-DE-MONTACARGAS

- **URL:** https://github.com/KenzoJeans/MANTENIMIENTO-DE-MONTACARGAS
- **Propósito:** Seguimiento de mantenimiento y estado de montacargas.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-06T20:33:16Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** No documentado
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### Matriz-de-compatibilidad

- **URL:** https://github.com/KenzoJeans/Matriz-de-compatibilidad
- **Propósito:** Consulta de compatibilidad química y manejo seguro de sustancias.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-09-09T14:51:12Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** pandas, streamlit, plotly, requests.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### MONITOREO-DE-CAMPA-AS-AMBIENTALES

- **URL:** https://github.com/KenzoJeans/MONITOREO-DE-CAMPA-AS-AMBIENTALES
- **Propósito:** Dashboard de campañas ambientales e impacto ambiental.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-06T20:27:34Z
- **Ejecución local:** `streamlit run archivo.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit>=1.32.0, pandas>=2.0.0, plotly>=5.20.0, openpyxl>=3.1.0, numpy>=1.26.0, reportlab.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### MONITOREO-DE-HOJAS-DE-SEGURIDAD

- **URL:** https://github.com/KenzoJeans/MONITOREO-DE-HOJAS-DE-SEGURIDAD
- **Propósito:** Consulta y monitoreo de hojas de seguridad química (SGA).
- **Descripción del repositorio:** Repositorio para el almacenamiento y consulta de hojas y fichas de seguridad de productos químicos utilizados en la Planta de Tratamiento de Agua Residual y en planta de producción.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-06T20:31:02Z
- **Ejecución local:** `streamlit run streamlit_app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit>=1.35.0, pandas>=2.0.0.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### MONITOREO-DE-ILUMINACION-EN-AREAS-DE-TRABAJO

- **URL:** https://github.com/KenzoJeans/MONITOREO-DE-ILUMINACION-EN-AREAS-DE-TRABAJO
- **Propósito:** Monitoreo de iluminación y cumplimiento en áreas de trabajo.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-06T20:35:02Z
- **Ejecución local:** `streamlit run archivo.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit>=1.35.0, pandas>=2.0.0, plotly>=5.20.0, numpy>=1.24.0, requests>=2.31.0, openpyxl>=3.1.0.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### Reporte-de-mantenimiento-tintorer-a

- **URL:** https://github.com/KenzoJeans/Reporte-de-mantenimiento-tintorer-a
- **Propósito:** Asistente de voz y reporte de mantenimiento en tintorería.
- **Descripción del repositorio:** Interfaz de voz para reportes de mantenimiento en tintorería
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-08-27T19:48:41Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, audio-recorder-streamlit, google-genai, edge-tts, streamlit-lottie, requests.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** No disponible
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### SOPORTE-DE-EQUIPOS-SISTEMAS

- **URL:** https://github.com/KenzoJeans/SOPORTE-DE-EQUIPOS-SISTEMAS
- **Propósito:** Control de mantenimiento de equipos de hardware y software.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-10T15:42:01Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, pandas, plotly, streamlit-drawable-canvas==0.13.0, Pillow, openpyxl, requests, reportlab.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

### VISITA-TECNICA-UNIVERSIDAD-CENTRAL

- **URL:** https://github.com/KenzoJeans/VISITA-TECNICA-UNIVERSIDAD-CENTRAL
- **Propósito:** Ficha técnica, recorridos 3D y evaluación de conocimiento de la PTAR.
- **Descripción del repositorio:** No registrada.
- **Lenguaje principal:** Python
- **Visibilidad:** Pública
- **Última actualización registrada:** 2026-11-06T20:46:24Z
- **Ejecución local:** `streamlit run app.py`
- **Dependencias declaradas:** Sí
- **Paquetes:** streamlit, qrcode[pil], plotly, requests, pillow.
- **Secretos/configuración sensible:** No se detectó un archivo local de secretos.
- **Automatización CI/CD:** No se detectó workflow de GitHub Actions.
- **README:** Sí
- **Pendiente por validar:** URL productiva, propietario responsable, fecha de puesta en producción, base de datos oficial y procedimiento de respaldo.

## 5. Patrones tecnológicos identificados

- **Framework principal:** Streamlit.
- **Datos:** Google Sheets, Supabase/PostgreSQL, CSV/XLSX y servicios Google Apps Script.
- **Visualización:** Plotly y HTML/CSS embebido.
- **Salida:** PDF, Excel y envío de correo/WhatsApp según la aplicación.
- **Despliegue:** mayoritariamente compatible con Streamlit Community Cloud; algunos proyectos contienen Dev Containers.
- **Configuración:** mezcla de secretos, constantes en código y URLs de hojas precargadas.
- **Seguridad:** existen contraseñas, servicios GCP y claves externos configurados fuera del flujo uniforme. El repositorio debe revisarse antes de compartirlo públicamente.

## 6. Errores comunes y correcciones

| Síntoma | Causa probable | Diagnóstico | Corrección preventiva |
|---|---|---|---|
| `st.secrets` no existe o lanza KeyError | Faltan secretos locales o de Streamlit Cloud | Revisar `.streamlit/secrets.toml` local y Secrets del despliegue | Crear plantilla `secrets.toml.example`, sin valores reales |
| Google Sheets no carga | Hoja privada, URL incorrecta o hoja no publicada | Probar exportación CSV y comprobar permisos de enlace | Usar un servicio account documentado o publicación controlada |
| Cambios en columnas no aparecen | Encabezados renombrados o esquema de hoja modificado | Comparar nombres esperados contra la hoja | Centralizar nombres de columnas y validar el esquema al iniciar |
| Supabase rechaza operaciones | URL o key incorrecta, RLS, política o clave sin permisos | Revisar error/API y políticas de tabla | Documentar RLS, rol y permisos mínimos por tabla |
| PDF o imagen no se genera | Falta dependencia gráfica o librería del sistema | Revisar log completo del despliegue | Agregar dependencia al `requirements.txt` y probar desde limpio |
| La aplicación usa datos viejos | Caché de Streamlit con TTL o base sin actualización | Ejecutar limpieza de caché y revisar TTL | Exponer botón “Actualizar” y documentar frecuencia |
| `ModuleNotFoundError` | Dependencia no declarada o nombre distinto a su importación | Leer el primer trace y comparar imports/requirements | Congelar versiones y usar entorno limpio |
| Apps Script no responde | Webhook desactualizado, permisos o script revocado | Probar URL y revisar ejecución del script | Mover configuración a secretos y documentar redeploy |
| Contraseña o clave visible | Credencial codificada o archivo accidentalmente versionado | Buscar patrones y revisar historial Git | Rotar credencial, limpiar exposición y usar gestión de secretos |
| Recurso de Drive no se muestra | Archivo sin permiso público o enlace incompleto | Abrir el enlace con una cuenta sin acceso | Compartir por cuenta de servicio o restringir el contenido operativo |

## 7. Procedimiento para iniciar a trabajar

### Preparación
1. Solicitar acceso al repositorio y confirmar si el proyecto es público o privado.
2. Confirmar la rama principal, el propietario funcional y el entorno productivo.
3. Crear una cuenta GitHub y configurar autenticación por SSH o HTTPS.
4. Instalar Git, Python compatible y VS Code o el editor acordado.
5. Crear un issue o tarea con el objetivo, alcance y criterio de aceptación.

### Primera ejecución
1. Clonar el repositorio: `git clone <URL-del-repositorio>`.
2. Ingresar al proyecto: `cd <repositorio>`.
3. Crear entorno virtual: `python -m venv .venv`.
4. Activarlo en Windows con `source .venv/Scripts/activate` o en Linux/macOS con `source .venv/bin/activate`.
5. Instalar dependencias: `pip install -r requirements.txt`.
6. Crear `.streamlit/secrets.toml` local a partir de la plantilla del proyecto, nunca con valores reales del repositorio.
7. Ejecutar el archivo identificado en la ficha: `streamlit run app.py`.
8. Verificar acceso a la fuente de datos y registrar cualquier falla reproducible.

### Desarrollo
1. Actualizar la rama principal: `git switch main && git pull origin main`.
2. Crear rama: `git switch -c feature/<descripcion-corta>`.
3. Cambiar una unidad funcional a la vez.
4. Ejecutar localmente y probar los casos principales y los errores previstos.
5. Revisar secretos, datos personales y credenciales antes de crear el commit.
6. Confirmar cambios con un mensaje claro: `git add ...`, `git commit -m "Describe el cambio"`.
7. Publicar: `git push -u origin feature/<descripcion-corta>`.
8. Abrir un Pull Request hacia `main` y solicitar revisión técnica y funcional.

### Despliegue
1. Confirmar secretos y variables en Streamlit Cloud antes del despliegue.
2. Verificar permisos de Google Sheets, Drive, Supabase o webhook.
3. Ejecutar desde una instalación limpia.
4. Validar en la URL productiva con datos de prueba.
5. Registrar versión, responsable, fecha y resultados en el repositorio o documento operativo.
6. Hacer reversión a la rama/versión anterior si el despliegue afecta producción.

## 8. Convenciones mínimas recomendadas

- Mantener `README.md` con propósito, instalación, ejecución, variables, despliegue y responsable.
- Incluir `.env.example` o `secrets.toml.example` según corresponda.
- No versionar secretos ni bases de datos locales.
- Centralizar fuentes de datos y nombres de columnas.
- Agregar validaciones claras para permisos y esquema de datos.
- Usar ramas `main`, `feature/...`, `fix/...` y `docs/...`.
- Ejecutar revisión manual antes de cada merge.
- Crear respaldo/exportación periódica de los datos operativos.
- Definir propietario técnico y propietario funcional por aplicación.

## 9. Checklist antes de entregar una aplicación

- [ ] El README describe propósito y alcance.
- [ ] Existe una ruta clara de instalación y ejecución.
- [ ] Las dependencias están completas.
- [ ] Los secretos están fuera del código y del control de versiones.
- [ ] Los permisos y roles de datos están probados.
- [ ] Se documentó la fuente oficial y su esquema.
- [ ] El flujo principal fue probado localmente.
- [ ] Los errores principales muestran mensajes útiles.
- [ ] La URL productiva está registrada.
- [ ] Existe respaldo o exportación de datos.
- [ ] El responsable técnico y funcional están definidos.
- [ ] El despliegue fue aprobado y registrado.

## 10. Datos pendientes de completar por equipo

- URLs y nombres de entorno de producción.
- Cuentas y propietarios de Streamlit Cloud, Google Workspace y Supabase.
- Fecha real de puesta en producción.
- Usuarios y responsabilidades funcionales.
- Inventario de Apps Script y webhooks externos.
- Esquema oficial de cada hoja o tabla.
- Procedimientos de respaldo y restauración.
- Dependencias de cada aplicación sobre otras piezas.
- Estado de soporte, mantenimiento y cierre de incidencias.

---
Fin del documento inicial. Este archivo puede editarse directamente en Markdown y compartir con Claude u otros colaboradores.
