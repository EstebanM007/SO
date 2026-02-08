# 📘 Guía Completa: Reinstalación de Windows con Respaldo de Drivers

Esta guía detalla el proceso completo para reinstalar Windows manteniendo los drivers necesarios y resolviendo problemas comunes durante la instalación.

## 🔧 Herramienta: Rufus

Para crear el USB booteable, usa **Rufus**:

🔗 [rufus.ie](https://rufus.ie/es/)

- Gratuito, portable y confiable
- Compatible con Windows 10/11
- Soporta UEFI y Legacy BIOS

---

## 📑 Tabla de Contenidos

1. [Preparación: Exportar Drivers](#1-preparación-exportar-drivers)
2. [Cargar Drivers Durante la Instalación](#2-cargar-drivers-durante-la-instalación)
3. [Instalar Drivers Después de Reinstalar](#3-instalar-drivers-después-de-reinstalar)
4. [Métodos Avanzados con WinPE](#4-métodos-avanzados-con-winpe)
5. [Configuración de Ediciones con ei.cfg](#5-configuración-de-ediciones-con-eicfg)
6. [Buenas Prácticas y Tips](#6-buenas-prácticas-y-tips)

---

## 1. Preparación: Exportar Drivers

### 🔹 Método Principal (Recomendado)

Antes de reinstalar Windows, exporta todos los drivers instalados:

- Abrir CMD como Administrador

```cmd
mkdir C:\DriversBackup
pnputil /export-driver * C:\DriversBackup
```

**¿Qué hace este comando?**
- Exporta todos los paquetes de drivers del Driver Store de Windows
- Incluye archivos `.inf`, `.sys` y otros componentes necesarios
- Los guarda en una carpeta organizada y lista para usar (en este caso en la carpeta creada en el `directorio C:`)

### 💾 Respaldo en USB

1. Copia la carpeta `C:\DriversBackup` a un USB
2. **Recomendación**: Nombra la carpeta claramente (ej: `DriversBackup_Laptop_2026`)
3. Verifica que los archivos se hayan copiado correctamente

---

## 2. Cargar Drivers Durante Instalación (Solo Si Es Necesario)

### ⚠️ ¿Cuándo necesitas esto?

Solo usa este paso si durante la instalación:
- ❌ No detecta tu disco duro/SSD
- ❌ El mouse/touchpad no funciona
- ❌ El teclado no responde

Si todo funciona normalmente, **salta al paso 3**.

### 🖱️ Cargar Driver Oficial

1. Descarga previamente el driver específico del fabricante
2. En la pantalla de instalación, haz clic en **"Cargar controlador"**
3. Navega hasta tu USB → carpeta del driver
4. Selecciona el archivo `.inf` correcto
5. Continúa con la instalación

**Ejemplos de drivers necesarios:**
- **Intel RST**: Para discos con tecnología Intel Rapid Storage
- **NVMe**: Para SSDs NVMe que Windows no detecta
- **Touchpad**: Si usas laptop y el touchpad no funciona

> **Nota**: El backup de paso 1 puede usarse como alternativa, pero los nombres genéricos (oem0.inf, oem1.inf, etc.) dificultan identificar el driver correcto. Es más eficiente usar drivers oficiales con nombres descriptivos o tratar de instalar todos los drives con el paso 4.

---

## 3. Instalar Drivers Después de Reinstalar

### 🚀 Instalación Masiva (Método Rápido)

Una vez que Windows esté instalado:

- Abrir CMD como Administrador
- Cambiar D: por la letra de tu USB

```cmd
pnputil /add-driver D:\DriversBackup\*.inf /subdirs /install
```

### 🔧 Método Alternativo (Administrador de Dispositivos)

1. Presiona `Win + X` → **Administrador de dispositivos**
2. Click derecho en el dispositivo → **Actualizar controlador**
3. Selecciona **"Buscar controladores en mi equipo"**
4. Navega a la carpeta `DriversBackup` en tu USB
5. Marca **"Incluir subcarpetas"**
6. Haz clic en **"Siguiente"**

---

## 4. Métodos Avanzados con WinPE

### ⌨️ Acceso a la Consola Durante la Instalación

Cuando el instalador de Windows no detecta dispositivos (mouse, teclado, discos):

**Paso 1: Abrir CMD**
```
Presiona: Shift + F10
```

**Paso 2: Identificar la Letra del USB**
```cmd
diskpart
list volume
exit
```

Observa la columna **"Ltr"** para identificar tu USB (ej: `E:`)

### 📂 Cargar Drivers Manualmente

#### Opción A: Cargar un driver específico
```cmd
drvload E:\DriversBackup\<carpeta>\driver.inf
```

#### Opción B: Cargar todos los drivers automáticamente (Recomendado)
```cmd
for /r E:\DriversBackup %f in (*.inf) do drvload "%f"
```

> **Nota**: Si usas este comando en un archivo `.bat`, cambia `%f` por `%%f`

**Paso 3: Actualizar el Instalador**

Después de cargar los drivers:
1. Cierra la ventana de CMD
2. En el instalador presiona **"Actualizar"** / **"Refresh"** (o `Alt + A`)
3. Los dispositivos deberían aparecer

---

## 5. Configuración de Ediciones con ei.cfg

### 📝 Crear el Archivo ei.cfg

Para seleccionar la edición de Windows durante la instalación:

**Paso 1: Crear el archivo**

Abre el Bloc de notas y copia este contenido:

```ini
[EditionID]
[Channel]
Retail
[VL]
0
```

**Paso 2: Guardar correctamente**
- Nombre: `ei.cfg`
- ⚠️ **Importante**: Verifica que NO se guarde como `ei.cfg.txt`
- En "Guardar como tipo" selecciona **"Todos los archivos (*.*)"**

**Paso 3: Ubicar en el USB**
1. Inserta tu USB booteable
2. Navega a la carpeta `sources`
3. Copia `ei.cfg` dentro de esta carpeta

**Resultado**: Al arrancar desde el USB, el instalador mostrará todas las ediciones disponibles (Home, Pro, Enterprise, etc.)

---

## 6. Buenas Prácticas y Tips

### ✅ Antes de Reinstalar

- [ ] **Verifica el espacio**: Asegúrate de que el USB tenga suficiente espacio (mínimo 8GB recomendado)
- [ ] **Doble respaldo**: Guarda los drivers también en la nube (OneDrive, Google Drive)
- [ ] **Lista de programas**: Anota las aplicaciones que necesitarás reinstalar
- [ ] **Claves de producto**: Guarda las licencias de software importante
- [ ] **Respaldo completo**: Haz backup de tus datos personales (documentos, fotos, etc.)

### 🔍 Durante el Proceso

- **Conexión a Internet**: Si es posible, conecta el equipo por cable Ethernet antes de reinstalar
- **Drivers críticos primero**: Prioriza controladores de chipset, almacenamiento y red
- **Desconecta periféricos**: Retira dispositivos USB innecesarios durante la instalación
- **Modo UEFI/Legacy**: Verifica que el modo de arranque sea el correcto en la BIOS

### 🛠️ Después de Reinstalar

1. **Actualiza Windows**: `Configuración → Windows Update`
2. **Instala drivers del fabricante**: Visita el sitio web del fabricante para drivers actualizados
3. **Herramientas útiles**:
   - **Snappy Driver Installer**: Para detectar drivers faltantes
   - **Driver Booster**: Alternativa para actualización automática
   - **3DP Chip**: Identifica hardware y busca drivers
4. **Verifica el Administrador de Dispositivos**: Busca signos de exclamación amarillos

### ⚡ Optimizaciones Post-Instalación

- Desactiva aplicaciones de inicio innecesarias
- Configura puntos de restauración del sistema
- Actualiza BIOS/UEFI (si está disponible y es necesario)
- Ejecuta `sfc /scannow` para verificar archivos del sistema
- Configura Windows Defender o tu antivirus preferido

### 🚨 Solución de Problemas Comunes

| Problema | Solución |
|----------|----------|
| USB no bootea | Verifica el orden de arranque en BIOS |
| Discos no aparecen | Carga drivers de almacenamiento (Intel RST, NVMe) |
| Mouse/touchpad no funciona | Usa método WinPE con `drvload` |
| Instalación se congela | Desconecta periféricos, verifica RAM |
| Error de activación | Verifica clave de producto o cuenta Microsoft |

### 📌 Comandos Útiles de Referencia

```cmd
# Ver drivers instalados actualmente
pnputil /enum-drivers

# Eliminar un driver específico
pnputil /delete-driver oem##.inf /uninstall

# Ver información de hardware
systeminfo
wmic bios get serialnumber

# Verificar integridad del sistema
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

---

# 📋 Guía Completa de Comandos de Windows y CMD mas usados

## 🖥️ Comandos de Windows (Teclas de Acceso Rápido)

### Combinaciones Básicas del Sistema
- **Win** - Abrir el menú Inicio
- **Win + E** - Abrir el Explorador de archivos
- **Win + D** - Mostrar/ocultar el escritorio
- **Win + L** - Bloquear el equipo
- **Win + I** - Abrir Configuración de Windows
- **Win + S** - Abrir búsqueda de Windows
- **Win + R** - Abrir ventana "Ejecutar"
- **Win + X** - Abrir menú de acceso rápido
- **Win + Tab** - Vista de tareas
- **Win + PrtScn** - Captura de pantalla completa
- **Win + Shift + S** - Captura de pantalla parcial (Snipping Tool)

### Gestión de Ventanas
- **Win + ←/→** - Ajustar ventana a la mitad izquierda/derecha
- **Win + ↑** - Maximizar ventana
- **Win + ↓** - Minimizar/restaurar ventana
- **Alt + Tab** - Cambiar entre aplicaciones abiertas
- **Alt + F4** - Cerrar ventana activa
- **Ctrl + Shift + Esc** - Abrir Administrador de tareas

### Escritorios Virtuales
- **Win + Ctrl + D** - Crear nuevo escritorio virtual
- **Win + Ctrl + F4** - Cerrar escritorio virtual actual
- **Win + Ctrl + ←/→** - Cambiar entre escritorios virtuales

### Accesibilidad
- **Win + U** - Abrir Centro de accesibilidad
- **Win + +** - Abrir Lupa (zoom)
- **Win + Esc** - Cerrar Lupa

---

## 💻 Comandos de CMD (Símbolo del Sistema)

### Navegación y Gestión de Archivos

#### Navegación de Directorios
```cmd
cd [ruta]              # Cambiar de directorio
cd ..                  # Subir un nivel
cd \                   # Ir al directorio raíz
dir                    # Listar archivos y carpetas
dir /a                 # Mostrar archivos ocultos
dir /s                 # Listar incluyendo subdirectorios
tree                   # Mostrar estructura de árbol de directorios
```

#### Gestión de Archivos y Carpetas
```cmd
mkdir [nombre]         # Crear directorio (o md)
rmdir [nombre]         # Eliminar directorio vacío (o rd)
rmdir /s [nombre]      # Eliminar directorio con contenido
copy [origen] [destino]  # Copiar archivos
xcopy [origen] [destino] /s  # Copiar directorios completos
move [origen] [destino]      # Mover archivos o carpetas
del [archivo]          # Eliminar archivo
del *.txt              # Eliminar todos los archivos .txt
ren [antiguo] [nuevo]  # Renombrar archivo o carpeta
type [archivo]         # Mostrar contenido de archivo
echo texto > archivo.txt     # Crear archivo con texto
attrib +h [archivo]    # Ocultar archivo
attrib -h [archivo]    # Mostrar archivo oculto
```

### Información del Sistema

```cmd
systeminfo             # Información detallada del sistema
hostname               # Mostrar nombre del equipo
ver                    # Versión de Windows
date                   # Mostrar/cambiar fecha
time                   # Mostrar/cambiar hora
cls                    # Limpiar pantalla
exit                   # Cerrar CMD
```

### Gestión de Discos

```cmd
diskpart               # Herramienta de particiones
chkdsk C:              # Verificar disco
chkdsk C: /f           # Reparar errores en disco
format D:              # Formatear disco D
label D: [nombre]      # Cambiar etiqueta de disco
vol                    # Mostrar etiqueta y número de serie
```

### Red y Conectividad

```cmd
ipconfig               # Mostrar configuración IP
ipconfig /all          # Información detallada de red
ipconfig /release      # Liberar dirección IP
ipconfig /renew        # Renovar dirección IP
ipconfig /flushdns     # Limpiar caché DNS
ping [dirección]       # Probar conexión
ping google.com -t     # Ping continuo
tracert [dirección]    # Rastrear ruta de paquetes
netstat                # Mostrar conexiones activas
netstat -an            # Todas las conexiones y puertos
nslookup [dominio]     # Consultar DNS
arp -a                 # Mostrar tabla ARP
getmac                 # Mostrar dirección MAC
```

### Gestión de Procesos

```cmd
tasklist               # Listar procesos en ejecución
tasklist /svc          # Procesos con servicios
taskkill /im [proceso] # Finalizar proceso por nombre
taskkill /pid [número] # Finalizar proceso por ID
taskkill /f /im notepad.exe  # Forzar cierre de Notepad
```

### Usuarios y Permisos

```cmd
net user               # Listar usuarios
net user [nombre]      # Info de usuario específico
net user [nombre] [contraseña] /add  # Crear usuario
net user [nombre] /delete            # Eliminar usuario
net localgroup         # Listar grupos
net localgroup administrators  # Ver miembros de administradores
whoami                 # Mostrar usuario actual
runas /user:admin cmd  # Ejecutar como otro usuario
```

### Servicios de Windows

```cmd
net start              # Listar servicios activos
net start [servicio]   # Iniciar servicio
net stop [servicio]    # Detener servicio
sc query               # Consultar servicios
sc config [servicio] start=auto  # Configurar inicio automático
```

### Gestión de Energía

```cmd
shutdown /s            # Apagar equipo
shutdown /r            # Reiniciar equipo
shutdown /l            # Cerrar sesión
shutdown /h            # Hibernar
shutdown /a            # Cancelar apagado
shutdown /s /t 60      # Apagar en 60 segundos
powercfg /list         # Listar planes de energía
powercfg /batteryreport  # Generar informe de batería
```

### Comandos de Archivo por Lotes (Batch)

```cmd
@echo off              # Ocultar comandos en pantalla
echo [texto]           # Mostrar texto
pause                  # Pausar ejecución
rem [comentario]       # Agregar comentario
set variable=valor     # Crear variable
%variable%             # Usar variable
if exist [archivo]     # Comprobar si existe archivo
goto [etiqueta]        # Saltar a etiqueta
call [script.bat]      # Ejecutar otro script
```

### Otros Comandos Útiles

```cmd
help                   # Mostrar comandos disponibles
[comando] /?           # Ayuda sobre comando específico
color 0a               # Cambiar colores de CMD
title [texto]          # Cambiar título de ventana CMD
prompt [texto]         # Personalizar prompt
doskey /history        # Mostrar historial de comandos
clip < [archivo]       # Copiar contenido al portapapeles
sfc /scannow           # Verificar integridad de archivos del sistema
driverquery            # Listar controladores instalados
wmic product get name  # Listar programas instalados
assoc                  # Mostrar asociaciones de archivos
ftype                  # Mostrar tipos de archivos
where [comando]        # Localizar ejecutable
```

### Comandos de Red Avanzados

```cmd
route print                                     # Mostrar tabla de enrutamiento
netsh wlan show profiles                        # Mostrar perfiles WiFi guardados
netsh wlan show profile name="WiFi" key=clear   # Ver contraseña WiFi
netsh interface show interface                  # Mostrar interfaces de red
netsh advfirewall show allprofiles              # Estado del firewall
```

---

## 📝 Notas Importantes

- Para ejecutar CMD como administrador: clic derecho en el icono de CMD y seleccionar "Ejecutar como administrador"
- Los comandos no distinguen entre mayúsculas y minúsculas
- Usa comillas para rutas con espacios: `cd "C:\Program Files"`
- El comodín `*` representa cualquier conjunto de caracteres
- El comodín `?` representa un solo carácter
- Para detener un comando en ejecución: **Ctrl + C**

---

## 🔧 Comandos Avanzados de PowerShell

Si necesitas funcionalidades más avanzadas, considera usar PowerShell en lugar de CMD:
- **Win + X** → Seleccionar "Windows PowerShell" o "Terminal"
- PowerShell tiene cmdlets más potentes como `Get-Process`, `Get-Service`, `Test-Connection`, etc.

---

**💡 Tip:** Usa `Tab` para autocompletar nombres de archivos y carpetas en CMD.

## 📞 Recursos Adicionales

- **Sitio oficial de Microsoft**: [support.microsoft.com](https://support.microsoft.com)
- **Herramienta de creación de medios**: [microsoft.com/software-download](https://www.microsoft.com/software-download)
- **Foros de soporte**: TenForums, Microsoft Community

---

## ⚠️ Advertencias Importantes

- **Licencias OEM**: Los drivers OEM pueden no funcionar en instalaciones limpias de retail
- **Drivers firmados**: Windows requiere drivers firmados digitalmente
- **Compatibilidad**: Verifica compatibilidad de drivers con la versión de Windows a instalar
- **RAID**: Si usas configuración RAID, asegúrate de tener los drivers correctos ANTES de instalar

---

**Versión**: 1.0  
**Última actualización**: Enero 2026  
**Compatibilidad**: Windows 10/11