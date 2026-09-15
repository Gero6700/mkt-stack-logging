# MKT-Stack: Sistema de Logging y Monitoreo para MikroTik

![License](https://img.shields.io/badge/license-MIT-blue)
![Grafana](https://img.shields.io/badge/grafana-13.2.2-orange)
![Loki](https://img.shields.io/badge/loki-3.7.7-F5A623)
![Alloy](https://img.shields.io/badge/alloy-v1.19.2-blueviolet)
![syslog--ng](https://img.shields.io/badge/syslog--ng-4.11.0-2496ED)

Un stack completo de logging, procesamiento y visualización diseñado para centralizar y analizar registros de dispositivos MikroTik en tiempo real usando Docker.

> Verificado end-to-end el 2026-09-15: `compose.yaml` fija las versiones de
> imagen de arriba porque `loki-config.yaml` usaba opciones que las
> versiones `:latest` actuales de Loki ya no soportan (rompía el arranque).
> También se ajustó `syslog-ng.conf` para preservar el hostname real que
> envía cada MikroTik (`keep_hostname`) en vez de sobrescribirlo por DNS.

## 📋 Descripción General

**MKT-Stack** es una solución containerizada que captura logs de MikroTik vía syslog, los procesa extrayendo información estructurada, los almacena en una base de datos de series temporales y proporciona una interfaz visual moderna para análisis y alertas.

### Flujo de Datos

```
MikroTik Device (UDP → puerto configurado)
         ↓
    Syslog-ng (recibe & guarda archivos)
         ↓
  Shared Volume (/var/log/mikrotik/*.log)
         ↓
    Grafana Alloy (lee & parsea logs)
         ↓
 Loki (almacena logs estructurados)
         ↓
   Grafana (visualiza & alertas)
```

**Detalle del flujo:**
1. **Syslog-ng** escucha en UDP y crea archivos incrementales por dispositivo
2. **Alloy** lee esos archivos en tiempo real, aplica filtros, extrae campos
3. **Loki** indexa logs con labels para búsquedas rápidas
4. **Grafana** visualiza y genera alertas basadas en patrones

---

## 🏗️ Arquitectura de Componentes

### 1. **Syslog-ng**
Servidor de syslog que recibe logs UDP de dispositivos MikroTik y los almacena en archivos locales.

**Puerto en Docker:** 55514 → 514 (interno del contenedor)
**Puerto Real:** Configurable en `.env` mediante `SYSLOG_PORT`

⚠️ **IMPORTANTE:** El puerto que configures en `.env` es el que MikroTik debe usar. En el ejemplo está `55514:514`, significa que MikroTik envía a puerto `55514`.

**Volumen:** `shared-logs` → `/var/log/mikrotik/*.log`

**Configuración clave (`syslog-ng.conf`):**
- Escucha en todas las interfaces (`0.0.0.0:514` dentro del contenedor)
- Crea un archivo por hostname del dispositivo: `/var/log/mikrotik/${HOST}.log`
- Permisos `0644` para que Alloy pueda leer
- Buffer de 10000 líneas (`log-fifo-size`) para evitar pérdida de datos en picos
- Mantiene hostname original del dispositivo

### 2. **Grafana Alloy** (Agente de recolección y procesamiento)

Lee archivos de log generados por syslog-ng **en tiempo real**, los parsea extrayendo campos estructurados y los envía a Loki para indexación.

**Puerto:** 12345 (HTTP - métricas internas de Alloy)

#### 🔍 Procesamiento de Logs (Pipeline detallado)

El archivo `alloy/config.alloy` define un pipeline de 5 etapas que transforma logs sin procesar en datos estructurados:

**Etapa 1: Detección de archivos**
```alloy
local.file_match "mikrotik_files" {
    path_targets = [{"__path__" = "/var/log/mikrotik/*.log"}]
}

loki.source.file "mikrotik_logs" {
    targets       = local.file_match.mikrotik_files.targets
    forward_to    = [loki.process.process_logs.receiver]
    tail_from_end = false
}
```
- Detecta automáticamente archivos `.log` nuevos en `/var/log/mikrotik/`
- `tail_from_end = false` significa que lee desde el principio (para archivos nuevos)
- Monitorea cambios incrementales en tiempo real

---

**Etapa 2: Extracción de campos base (Regex)**
```alloy
stage.regex {
    expression = "^(?P<time>\\S+\\s+\\d+\\s+\\d+:\\d+:\\d+)\\s+(?P<device>\\S+)\\s+(?P<content>.*)$"
}
```

**Qué captura:**
- `time`: Timestamp (ej: `Feb  5 14:23:45`) - soporta espacios dobles de MikroTik
- `device`: Hostname del dispositivo (ej: `MK-MAIN`)
- `content`: El resto del mensaje (todo lo que viene después)

**Ejemplo de log original:**
```
Feb  5 14:23:45 MK-MAIN interface: [error] ether1: Shutting down link
```

**Resultado tras regex:**
```
time: "Feb  5 14:23:45"
device: "MK-MAIN"
content: "interface: [error] ether1: Shutting down link"
```

---

**Etapa 3: Filtro anti-ruido**
```alloy
stage.drop {
    source = "content"
    expression = ".*ansible_shr.*"
}
```

**Qué hace:**
- ❌ **Descarta completamente** cualquier log que contenga "ansible_shr" en el contenido
- Evita saturar Loki con logs de herramientas de provisioning/configuración
- Solo busca en el campo `content`, no en otros

**Ejemplo descartado:**
```
Feb  5 14:23:45 MK-MAIN system: [info] Script execution: ansible_shr_update
```
→ **ELIMINADO** (no llega a Loki)

---

**Etapa 4: Extracción de tipo de evento**
```alloy
stage.regex {
    source     = "content"
    expression = "\\[(?P<event_type>[^\\]]+)\\]"
}
```

**Qué captura:**
- Busca texto dentro de corchetes `[...]` en el content
- Lo guarda en label `event_type`
- Si no hay corchetes, el campo queda vacío (no falla)

**Ejemplos:**
```
"interface: [error] ether1..."        → event_type: "error"
"system: [warning] High CPU usage"    → event_type: "warning"
"script: some random message"         → event_type: (vacío)
```

---

**Etapa 5: Extracción de tópicos**
```alloy
stage.regex {
    source     = "content"
    expression = "(?:\\[.*\\]\\s+)?(?P<topics>[\\w,!-]+):"
}
```

**Qué captura:**
- Busca palabras/categorías que terminan en `:` (dos puntos)
- Soporta múltiples tópicos separados por comas
- Ignora corchetes si existen antes
- Captura caracteres: letras, números, guionbajos, comas, exclamación

**Ejemplos:**
```
"interface: [error]..."               → topics: "interface"
"system,info: [alert]..."             → topics: "system,info"
"network,routing,bgp: packet loss"    → topics: "network,routing,bgp"
"bridge: ether1 up"                   → topics: "bridge"
```

---

**Etapa 6: Asignación de labels estáticos y dinámicos**
```alloy
stage.static_labels {
    values = {
        job = "mikrotik_logs",
    }
}

stage.labels {
    values = {
        device     = "device",
        event_type = "event_type",
        topics     = "topics",
    }
}
```

**Qué hace:**
- **Static:** Agrega `job="mikrotik_logs"` a TODOS los logs (identificador de origen)
- **Dynamic:** Convierte campos extraídos en labels Loki indexables
  - `device` → Label buscable (ej: `{device="MK-MAIN"}`)
  - `event_type` → Label searchable (ej: `{event_type="error"}`)
  - `topics` → Label searchable (ej: `{topics="interface"}`)

**Resultado final en Loki:**
```
{
  job="mikrotik_logs",
  device="MK-MAIN",
  event_type="error",
  topics="interface"
}
message: "interface: [error] ether1: Shutting down link"
```

---

#### 📊 Ejemplo completo de transformación

**Log original de MikroTik:**
```
Feb  5 14:23:45 MK-MAIN interface: [error] ether1: Shutting down link
```

**Después de todas las etapas:**
```
Labels:
  job        = "mikrotik_logs"
  device     = "MK-MAIN"
  event_type = "error"
  topics     = "interface"

Message: "interface: [error] ether1: Shutting down link"

Timestamp: 2024-02-05T14:23:45Z
```

**Consulta en Grafana:**
```logql
# Buscar todos los errores de interfaz
{topics="interface", event_type="error"}

# Errores en dispositivo específico
{device="MK-MAIN", event_type="error"}

# Cualquier cambio de interfaz
{topics~"interface"}
```

---

**Modificar los filtros:**

Para agregar/cambiar filtros, edita `alloy/config.alloy`:
1. Cambia el regex para extraer otros campos
2. Agrega `stage.drop` para descartar más logs
3. Reinicia Alloy: `docker compose restart alloy`
4. Verifica en logs: `docker compose logs -f alloy`

### 3. **Loki**
Base de datos de series temporales especializada en logs. Almacena logs estructurados con índices eficientes.

**Puerto:** 3100 (HTTP)
**Volumen:** `loki-data` → `/loki`

**Configuración:**
- **Schema:** v13 (TSDB)
- **Período de índices:** 24 horas
- **Retención:** 6 meses (4380 horas)
- **Compactación:** Automática

### 4. **Grafana**
Interfaz visual y de alertas. Se conecta a Loki para visualizar logs y crear dashboards.

**Puerto:** 3000 (HTTP)
**Volumen:** `grafana-data` → `/var/lib/grafana`

**Configuración desde `.env`:**
- Credenciales iniciales (usuario/contraseña admin)
- Configuración SMTP para alertas por email
- URL del servidor

---

## 🔌 Puertos y Configuración Rápida

| Servicio | Puerto | Protocolo | Desde (MikroTik) | Dentro Docker | Uso |
|----------|--------|-----------|------------------|---------------|-----|
| **Syslog-ng** | 55514* | UDP | ✅ `port=55514` | 514 | Recepción de logs |
| **Alloy** | 12345 | TCP | ❌ No accede | 12345 | Métricas (opcional) |
| **Loki** | 3100 | TCP | ❌ No accede | 3100 | Almacenamiento (Alloy accede aquí) |
| **Grafana** | 3000 | TCP | ❌ No accede | 3000 | Visualización (tú accedes en browser) |

*\*Puerto personalizable en `.env`*

---

## 🚀 Primeros Pasos Rápido

### 1. Clonar el repositorio
```bash
git clone https://github.com/Gero6700/mkt-stack-logging.git
cd mkt-stack-logging
```

### 2. Configurar variables de entorno

Copia el archivo de ejemplo y personalízalo:

```bash
cp .env.example .env
nano .env  # o edita con tu editor favorito
```

**Variables críticas a cambiar en `.env`:**
- `GF_SECURITY_ADMIN_PASSWORD` - Contraseña de Grafana (CAMBIAR)
- `GF_SMTP_HOST` - Servidor SMTP para alertas (ej: mail.example.com)
- `GF_SMTP_USER` - Usuario para SMTP
- `GF_SMTP_PASSWORD` - Contraseña para SMTP
- `GF_SMTP_FROM_ADDRESS` - Email de origen de alertas
- `SYSLOG_PORT` - Puerto donde escucha syslog-ng (por defecto 55514)

El archivo `.env` está protegido en `.gitignore` - **NUNCA será versionado en Git**.

### 3. Iniciar el stack

```bash
docker compose up -d
```

Esto levanta los 4 servicios leyendo automáticamente las variables de `.env`:
- syslog-ng (puerto configurado/UDP)
- Alloy (puerto 12345/TCP)
- Loki (puerto 3100/TCP)
- Grafana (puerto 3000/TCP)

### 4. Acceder a Grafana
- URL: `http://localhost:3000`
- Usuario: configurado en `.env` (por defecto `admin`)
- Contraseña: configurada en `.env`

### 5. Agregar Datasource Loki en Grafana
1. Settings → Data sources → Add
2. URL: `http://loki:3100`
3. Save & test

### 6. Configurar dispositivo MikroTik

En tu dispositivo MikroTik, envía logs vía syslog al servidor. Usa el puerto que hayas configurado en `.env`:

```
/system/logging/add action=send-to-remote address=<IP-DEL-HOST> \
  bsd-syslog=yes port=<PUERTO-CONFIGURADO> remote-address=<IP-DEL-HOST> \
  topics=system,network,interface
```

**Parámetros:**
- `<IP-DEL-HOST>`: IP del servidor donde corre el stack
- `<PUERTO-CONFIGURADO>`: Puerto mapeado en `.env` (ej: 55514 en el ejemplo)
- `topics`: Categorías de logs a enviar (puedes agregar más: `routing,bgp,wireless,ipsec`, etc.)

**Ejemplo con puerto 55514:**
```
/system/logging/add action=send-to-remote address=192.168.1.100 \
  bsd-syslog=yes port=55514 remote-address=192.168.1.100 \
  topics=system,network,interface,routing
```

---

## 📁 Estructura de Carpetas

```
mkt-stack-logging/
├── compose.yaml               # Orquestación de servicios
├── .env                        # Variables de entorno (NUNCA en Git)
├── .env.example                # Plantilla de variables
├── .gitignore                  # Exclusiones para Git
├── logrotate.conf              # Configuración de rotación de logs
├── syslog-ng/
│   └── syslog-ng.conf        # Configuración de receptor de logs
├── alloy/
│   ├── config.alloy          # Configuración de parseo de logs
│   └── config.alloy.bk       # Backup
├── loki/
│   └── loki-config.yaml      # Configuración de almacenamiento
├── grafana/                  # (vacío, datos en volumen)
└── README.md                 # Este archivo
```

---

## 🔧 Personalizar los filtros de Alloy

Si necesitas modificar cómo se procesan los logs, edita `alloy/config.alloy`:

### Ejemplo: Agregar un nuevo filtro anti-ruido

```alloy
// Descartar logs de actualizaciones automáticas
stage.drop {
    source = "content"
    expression = ".*automatic.*update.*"
}
```

### Ejemplo: Extraer un nuevo campo (usuario que ejecuta)

```alloy
stage.regex {
    source     = "content"
    expression = "user=(?P<user>\\S+)"
}
```

Luego agrégalo a los labels:
```alloy
stage.labels {
    values = {
        device     = "device",
        event_type = "event_type",
        topics     = "topics",
        user       = "user",  # Nuevo
    }
}
```

**Reinicia Alloy para que los cambios tomen efecto:**
```bash
docker compose restart alloy
```

**Verifica que funciona:**
```bash
docker compose logs -f alloy | grep -i "regex\|drop\|label"
```

---

## 🔧 Configuración de Logrotate

Para evitar que el volumen de logs crezca sin límite, se incluye configuración de logrotate:

**Archivo:** `/etc/logrotate.d/mikrotik-logs` (en el host)

```bash
# Ruta donde syslog-ng guarda los logs mapeados en compose.yaml
/var/lib/docker/volumes/mkt-stack_shared-logs/_data/*.log {
    size 250M
    rotate 5
    missingok
    notifempty
    copytruncate
    compress
    delaycompress
    create 0644 root root
}
```

**Qué hace:**
- `size 250M`: Rota archivos que superen 250MB
- `rotate 5`: Mantiene 5 versiones antiguas comprimidas
- `missingok`: No falla si archivos no existen
- `notifempty`: No rota archivos vacíos
- `copytruncate`: Copia y luego trunca (sin interrumpir syslog-ng)
- `compress`: Comprime archivos antiguos con gzip
- `delaycompress`: Comprime en el siguiente ciclo
- `create 0644 root root`: Crea nuevo archivo con permisos correctos

**Instalación en el host:**
```bash
sudo nano /etc/logrotate.d/mikrotik-logs
# Pega la configuración anterior
sudo logrotate -f /etc/logrotate.d/mikrotik-logs  # Test forzado
```

---

## 📊 Ejemplos de Queries en Grafana

Una vez los logs lleguen a Loki, puedes consultarlos:

```logql
# Todos los logs del dispositivo "MK-MAIN"
{device="MK-MAIN"}

# Logs de errores en redes
{device="MK-MAIN", topics="network"} | upstream_error

# Cambios de interfaz en las últimas 24h
{device="MK-MAIN"} | interface | status

# Alertas del sistema en rango de tiempo
{event_type="alert"}
```

---

## 🔐 Seguridad

### ⚠️ Importante
El archivo `.env` contiene credenciales SMTP y contraseñas:
- **NUNCA compartir con repositorio público**
- **Está incluido en `.gitignore`**
- Crea un nuevo `.env` en cada servidor (no copiar entre ambientes)

**En producción, considera:**
- Usar secretos de Docker en lugar de .env
- Cambiar contraseña admin de Grafana inmediatamente después del primer acceso
- Usar certificados SSL/TLS si accedes desde fuera de localhost
- Implementar autenticación LDAP/OAUTH en Grafana para múltiples usuarios

---

## 📈 Monitoreo y Troubleshooting

### Ver logs de los contenedores
```bash
docker compose logs -f syslog-ng
docker compose logs -f alloy
docker compose logs -f loki
docker compose logs -f grafana
```

### Verificar que los filtros funcionan

**1. Ver logs de Alloy en tiempo real:**
```bash
docker compose logs -f alloy
```
Busca mensajes de "processing" o errores de parsing.

**2. Verificar archivos que genera syslog-ng:**
```bash
docker compose exec syslog-ng ls -lh /var/log/mikrotik/
cat /var/lib/docker/volumes/mkt-stack_shared-logs/_data/MK-MAIN.log | tail -50
```

**3. Ver cómo se estructuran los logs en Loki:**
```bash
curl -s "http://localhost:3100/loki/api/v1/query?query={job=\"mikrotik_logs\"}" | jq .
```

**4. Confirmar que los labels se crean correctamente:**
```bash
# Ver todos los labels disponibles
curl -s "http://localhost:3100/loki/api/v1/labels" | jq .

# Ver valores de un label específico
curl -s "http://localhost:3100/loki/api/v1/label/device/values" | jq .
```

---

## 🐛 Debugging

### Los logs no aparecen en Grafana

**Checklist:**
1. ✅ MikroTik envía logs: `docker compose logs syslog-ng | grep -i "accepted\|udp"`
2. ✅ Se crean archivos: `ls -la /var/lib/docker/volumes/mkt-stack_shared-logs/_data/`
3. ✅ Alloy lee cambios: `docker compose logs alloy | grep -i "tailing\|new"`
4. ✅ Loki recibe datos: `curl http://localhost:3100/loki/ready`
5. ✅ Datasource Loki en Grafana funciona: Settings → Data sources → elige Loki → "Test"

---

### Syslog-ng no puede escribir archivos

**Síntoma:** Logs no aparecen en `/var/log/mikrotik/`

**Solución:**
```bash
# Verifica permisos del volumen
ls -la /var/lib/docker/volumes/mkt-stack_shared-logs/_data/

# Reinicia syslog-ng
docker compose restart syslog-ng

# Verifica logs de error
docker compose logs syslog-ng
```

---

### Alto consumo de disco

**Síntoma:** El volumen `shared-logs` o `loki-data` crece demasiado rápido

**Soluciones:**
1. Ejecuta logrotate manualmente:
   ```bash
   sudo logrotate -f /etc/logrotate.d/mikrotik-logs
   ```

2. Reduce retención de Loki en `loki/loki-config.yaml`:
   ```yaml
   limits_config:
     retention_period: 2160h  # 3 meses en lugar de 6
   ```
   Luego: `docker compose restart loki`

3. Usa filtros DROP más agresivos en Alloy para descartar logs innecesarios

---

### Filtros no están funcionando

**Síntoma:** Logs que deberían descartarse aparecen en Loki

**Verificación:**
```bash
# Muestra la configuración actual
docker compose exec alloy cat /etc/alloy/config.alloy

# Reinicia para cargar cambios
docker compose restart alloy

# Verifica que Alloy no tiene errores
docker compose logs alloy
```

---

### Los logs no tienen los labels esperados

**Síntoma:** En Grafana, `{event_type=""}` o `{topics=""}` están vacíos

**Probable causa:** Los logs no coinciden con el regex

**Solución:**
1. Extrae un log de ejemplo:
   ```bash
   docker compose exec syslog-ng tail -1 /var/log/mikrotik/MK-MAIN.log
   ```

2. Prueba el regex contra ese log (online tools como regex101.com)

3. Ajusta el regex en `config.alloy` si es necesario

4. Ejemplo de ajuste: si los logs tienen formato diferente al esperado, modifica:
   ```alloy
   stage.regex {
       expression = "^(?P<time>\\S+\\s+\\d+\\s+\\d+:\\d+:\\d+)\\s+(?P<device>\\S+)\\s+(?P<content>.*)$"
   }
   ```

---

## 🛠️ Mantenimiento

### Limpiar volumes (⚠️ borra datos)
```bash
docker compose down -v
```

### Actualizar imágenes
```bash
docker compose pull
docker compose up -d
```

### Aumentar retención de Loki (cambiar a 12 meses)
En `loki/loki-config.yaml`:
```yaml
limits_config:
  retention_period: 8760h  # 12 meses
```

---

## 📝 Notas Importantes

1. **Volume compartido:** El directorio `shared-logs` es vital para la comunicación entre syslog-ng y Alloy
2. **Permisos:** Alloy corre como root para leer archivos de syslog-ng correctamente
3. **Rendimiento:** Con muchos dispositivos, considera aumentar `log-fifo-size` en syslog-ng.conf
4. **Almacenamiento:** 6 meses de retención puede ocupar varios GB. Monitorea `/var/lib/docker/volumes/mkt-stack_loki-data/`

---

## 📞 Soporte & Contribuciones

Para problemas o mejoras, abre un issue o PR en el repositorio.

**Stack creado para:** Monitoreo centralizado de dispositivos MikroTik
**Versión:** 1.1
**Última actualización:** 2026-09-15
**Licencia:** MIT
