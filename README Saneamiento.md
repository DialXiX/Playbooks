# Automatización de Cumplimiento CIS — EPN
## TIC · Escuela Politécnica Nacional · CIS Debian Linux 11 Benchmark v2.0.0

---

## Índice

1. [Estructura del proyecto](#1-estructura-del-proyecto)
2. [Requisitos](#2-requisitos)
3. [Configuración inicial](#3-configuración-inicial)
4. [Playbook de Auditoría](#4-playbook-de-auditoría-pb_auditoria_cis_debian11yml)
5. [Playbook de Saneamiento](#5-playbook-de-saneamiento-pb_saneamiento_cis_debian11yml)
6. [Ejecución por sección](#6-ejecución-por-sección)
7. [Salidas generadas](#7-salidas-generadas)
8. [Flujo de trabajo recomendado](#8-flujo-de-trabajo-recomendado)
9. [Controles no automatizables](#9-controles-no-automatizables)
10. [Trazabilidad y control de acceso](#10-trazabilidad-y-control-de-acceso)

---

## 1. Estructura del proyecto

```
auditoria_cis/
├── pb_auditoria_cis_debian11.yml     ← Solo lectura. Mide cumplimiento.
├── pb_saneamiento_cis_debian11.yml   ← Aplica correcciones.
├── inventario.ini                    ← Nodos objetivo (editar antes de usar)
├── group_vars/
│   └── all.yml                       ← Variables globales y usuarios autorizados
├── reportes/                         ← Creada automáticamente al ejecutar
│   ├── <host>_cis_resumen_<ts>.json
│   ├── <host>_cis_detalle_<ts>.json
│   ├── <host>_sanea_resumen_<ts>.json
│   └── <host>_sanea_detalle_<ts>.json
├── logs/                             ← Creada automáticamente al ejecutar
│   └── ejecuciones.log               ← Log acumulativo, nunca se borra
└── README.md
```

---

## 2. Requisitos

| Componente | Versión mínima | Verificar con |
|---|---|---|
| Ansible | 2.10 | `ansible --version` |
| Python | 3.8 | `python3 --version` |
| community.general | 5.0 | `ansible-galaxy collection list` |
| Acceso SSH | — | Clave pública instalada en nodos objetivo |
| sudo sin contraseña | — | Para el usuario `auditor` en los nodos |

Instalar colecciones necesarias:

```bash
ansible-galaxy collection install community.general
```

---

## 3. Configuración inicial

### 3.1 Editar el inventario

Abrir `inventario.ini` y ajustar IPs y usuarios:

```ini
[laboratorio]
lab-debian01  ansible_host=192.168.56.10  ansible_user=auditor  ansible_port=22

[servidores_epn]
srv-moodle  ansible_host=10.0.1.10  ansible_user=auditor  ansible_port=22
```

### 3.2 Verificar conectividad

```bash
ansible all -i inventario.ini -m ping
```

Salida esperada:

```
lab-debian01 | SUCCESS => { "ping": "pong" }
```

### 3.3 Agregar operadores autorizados

Editar `group_vars/all.yml`:

```yaml
auditores_autorizados:
  - dpomboza
  - lmafla
  - auditor
```

Cada cambio debe committearse en Git para mantener trazabilidad de quién tiene autorización.

---

## 4. Playbook de Auditoría (`pb_auditoria_cis_debian11.yml`)

**No modifica nada en el sistema.** Solo lee y mide.

### Ejecución completa

```bash
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini
```

### Solo un grupo de nodos

```bash
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini --limit laboratorio
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini --limit lab-debian01
```

### Tags disponibles (auditoría)

| Tag | Sección CIS | Qué evalúa |
|---|---|---|
| `cis_1_1_1` | 1.1.1 | Módulos de filesystem deshabilitados (cramfs, jffs2, udf…) |
| `cis_1_1_2` | 1.1.2 | Particiones separadas y opciones nodev/nosuid/noexec |
| `cis_1_3` | 1.3 | AppArmor instalado y habilitado en bootloader |
| `cis_1_4` | 1.4 | Contraseña GRUB y permisos de grub.cfg |
| `cis_1_5` | 1.5 | ASLR, ptrace_scope, core dumps, prelink, apport |
| `cis_1_6` | 1.6 | Banners de login sin info del SO |
| `cis_2_1` | 2.1 | Servicios de servidor innecesarios inactivos |
| `cis_2_2` | 2.2 | Paquetes de cliente no deseados ausentes |
| `cis_2_3` | 2.3 | Un solo daemon NTP activo |
| `cis_2_4` | 2.4 | Permisos y restricciones de cron |
| `cis_3_1` | 3.1 | WiFi y Bluetooth deshabilitados |
| `cis_3_2` | 3.2 | Módulos de red deshabilitados (dccp, tipc, rds, sctp) |
| `cis_3_3` | 3.3 | 23 parámetros sysctl de red |
| `cis_4` | 4 | UFW instalado, activo, política deny por defecto |
| `cis_5_1` | 5.1 | SSH: PermitRootLogin, cifrados FIPS, MACs, timeouts |
| `cis_5_2` | 5.2 | Sudo: use_pty, logfile, NOPASSWD ausente |
| `cis_5_3` | 5.3 | PAM: minlen >= 14, faillock, pwquality |
| `cis_5_4` | 5.4 | PASS_MAX_DAYS, UID 0 único, root con contraseña |
| `cis_6_1` | 6.1 | AIDE instalado y con chequeo periódico |
| `cis_6_2` | 6.2 | Journald: Storage=persistent, Compress=yes |
| `cis_6_4` | 6.4 | Auditd: instalado, activo, reglas presentes |
| `cis_7_1` | 7.1 | Permisos /etc/passwd, /etc/shadow, archivos world-writable |
| `cis_7_2` | 7.2 | Shadow passwords, sin passwords vacíos, sin UIDs duplicados |
| `resumen` | — | Solo calcula métricas globales (sin ejecutar checks) |
| `reporte` | — | Solo genera archivos JSON (requiere haber ejecutado checks antes) |

### Ejemplos de auditoría parcial

```bash
# Auditar solo SSH
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini --tags cis_5_1

# Auditar toda la sección 5 (access control)
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini \
  --tags cis_5_1,cis_5_2,cis_5_3,cis_5_4

# Auditar red (módulos y sysctl)
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini \
  --tags cis_3_2,cis_3_3

# Auditar logging y auditoría del sistema
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini \
  --tags cis_6_1,cis_6_2,cis_6_4
```

---

## 5. Playbook de Saneamiento (`pb_saneamiento_cis_debian11.yml`)

**Modifica el sistema.** Aplicar siempre en laboratorio antes de producción.

### Modo simulación vs. modo real

| Variable | Comportamiento | Cuándo usar |
|---|---|---|
| `sanea_modo_prueba: false` (defecto) | Aplica cambios reales | Después de validar en laboratorio |
| `sanea_modo_prueba: true` | Recorre el flujo sin tocar nada | Para revisar el impacto antes de ejecutar |

```bash
# Modo simulación (recomendado primero)
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  -e "sanea_modo_prueba=true"

# Modo real
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini
```

El JSON de simulación incluye `"modo_prueba": true`. El log queda marcado como `MODO=PRUEBA`.

### Tags disponibles (saneamiento)

| Tag | Sección CIS | Qué corrige | Reversible |
|---|---|---|---|
| `sanea_1_1_1` | 1.1.1 | Crea `/etc/modprobe.d/cis_disabled_fs.conf`; descarga módulos cargados | Sí, eliminar el archivo |
| `sanea_1_3` | 1.3 | Instala apparmor; agrega parámetros en GRUB; habilita servicio | Sí |
| `sanea_1_5` | 1.5 | ASLR=2, ptrace=1, coredumps=0 en sysctl; desinstala prelink; deshabilita apport | Sí |
| `sanea_2_1` | 2.1 | Detiene y deshabilita servicios innecesarios | Sí, re-habilitar con systemctl |
| `sanea_2_2` | 2.2 | Desinstala paquetes cliente con `apt purge` | No trivialmente |
| `sanea_3_2` | 3.2 | Crea `/etc/modprobe.d/cis_disabled_net.conf`; descarga módulos | Sí, eliminar el archivo |
| `sanea_3_3` | 3.3 | Aplica 23 parámetros sysctl en `/etc/sysctl.d/99-cis-network.conf` | Sí, eliminar el archivo |
| `sanea_4` | 4 | Instala UFW; política deny; permite SSH; habilita UFW | Sí, `ufw disable` |
| `sanea_5_1` | 5.1 | Modifica sshd_config (hace backup con timestamp); recarga sshd | Sí, restaurar backup |
| `sanea_5_2` | 5.2 | Crea `/etc/sudoers.d/99-cis-hardening`; restringe su con pam_wheel | Sí, eliminar el archivo |
| `sanea_5_3` | 5.3 | Configura pwquality.conf y faillock.conf | Sí |
| `sanea_5_4` | 5.4 | PASS_MAX_DAYS=365, PASS_WARN_AGE=7 en login.defs | Sí |
| `sanea_6_1` | 6.1 | Instala aide; ejecuta aideinit; crea cron diario a las 05:00 | Sí |
| `sanea_6_2` | 6.2 | journald.conf: Storage=persistent, Compress=yes; reinicia journald | Sí |
| `sanea_6_4` | 6.4 | Instala auditd; audit=1 en GRUB; despliega 99-cis-audit.rules con 11 grupos de reglas | Sí, eliminar el archivo |
| `sanea_7_1` | 7.1 | Corrige propietario, grupo y permisos de 9 archivos críticos | Sí |

### Ejemplos de saneamiento parcial

```bash
# Sanear SOLO SSH
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini --tags sanea_5_1

# Sanear red (módulos + sysctl)
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_3_2,sanea_3_3

# Sanear toda la sección de logging
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_6_1,sanea_6_2,sanea_6_4

# Sanear PAM y cuentas de usuario
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_5_3,sanea_5_4

# Simular primero, aplicar después (SSH en un solo nodo)
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_5_1 --limit lab-debian01 -e "sanea_modo_prueba=true"

ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_5_1 --limit lab-debian01
```

> Al usar `--tags`, las tareas de resumen y generación de JSON se ejecutan igualmente porque comparten los mismos tags que cada sección. El JSON generado reflejará **solo los controles ejecutados**.

---

## 6. Ejecución por sección

### Correspondencia directa: auditoría → saneamiento

| La auditoría falla en... | Ejecutar saneamiento con... |
|---|---|
| `cis_1_1_1` | `sanea_1_1_1` |
| `cis_1_3` | `sanea_1_3` |
| `cis_1_5` | `sanea_1_5` |
| `cis_2_1` | `sanea_2_1` |
| `cis_2_2` | `sanea_2_2` |
| `cis_3_2` | `sanea_3_2` |
| `cis_3_3` | `sanea_3_3` |
| `cis_4` | `sanea_4` |
| `cis_5_1` | `sanea_5_1` |
| `cis_5_2` | `sanea_5_2` |
| `cis_5_3` | `sanea_5_3` |
| `cis_5_4` | `sanea_5_4` |
| `cis_6_1` | `sanea_6_1` |
| `cis_6_2` | `sanea_6_2` |
| `cis_6_4` | `sanea_6_4` |
| `cis_7_1` | `sanea_7_1` |
| `cis_1_1_2`, `cis_1_4`, `cis_7_2` | ⚠ Solo manual (ver sección 9) |

### Ejemplo completo: la auditoría detectó fallo en CIS 3.3

```bash
# 1. Confirmar el fallo
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini \
  --tags cis_3_3 --limit srv-moodle

# 2. Simular la corrección
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_3_3 --limit srv-moodle -e "sanea_modo_prueba=true"

# 3. Revisar el JSON generado para confirmar qué cambiaría
cat reportes/srv-moodle_sanea_detalle_*.json | python3 -m json.tool

# 4. Aplicar la corrección
ansible-playbook pb_saneamiento_cis_debian11.yml -i inventario.ini \
  --tags sanea_3_3 --limit srv-moodle

# 5. Re-auditar para confirmar
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini \
  --tags cis_3_3 --limit srv-moodle
```

---

## 7. Salidas generadas

### JSON de auditoría

| Archivo | Contenido |
|---|---|
| `<host>_cis_resumen_<ts>.json` | Porcentaje global, controles cumplidos/no cumplidos por sección |
| `<host>_cis_detalle_<ts>.json` | Estado individual de cada control, organizado por sección |

### JSON de saneamiento

| Archivo | Contenido |
|---|---|
| `<host>_sanea_resumen_<ts>.json` | Totales de remediados, ya_cumplían, fallidos, no_automatizables, efectividad_pct |
| `<host>_sanea_detalle_<ts>.json` | Cada control con estado_antes, estado_despues, accion y valores numéricos si aplica |

### Estructura de un control en el detalle de saneamiento

```json
"3.3_sysctl_net.ipv4.ip_forward": {
  "control":        "CIS 3.3 — sysctl: net.ipv4.ip_forward",
  "valor_esperado": "0",
  "estado_antes":   "non_compliant",
  "estado_despues": "compliant",
  "valor_antes":    "1",
  "valor_despues":  "0",
  "accion":         "remediado"
}
```

Los cuatro valores posibles del campo `accion`:

| Valor | Significado |
|---|---|
| `ya_cumplia` | Ya estaba conforme. No se hizo ningún cambio. |
| `remediado` | Estaba no conforme y fue corregido exitosamente. |
| `fallido` | Se intentó corregir pero el estado final sigue siendo no conforme. |
| `no_automatizable` | Requiere intervención manual (ver sección 9). |

### Log de trazabilidad

Ambos playbooks escriben en el mismo `logs/ejecuciones.log`. Ejemplo de dos entradas consecutivas:

```
2025-04-03T14:10:00Z | PLAYBOOK=pb_auditoria_cis_debian11.yml   | OPERADOR=dpomboza | NODOS=lab-debian01 | RESULTADOS=58.62% | ARCHIVOS_REPORTE=reportes/lab-debian01_cis_resumen_2025-04-03_141000.json
2025-04-03T14:22:05Z | PLAYBOOK=pb_saneamiento_cis_debian11.yml | OPERADOR=dpomboza | MODO=REAL | NODOS=lab-debian01 | RESULTADOS=remediados=12/fallidos=1/efectividad=92.31% | ARCHIVOS_REPORTE=reportes/lab-debian01_sanea_resumen_2025-04-03_142205.json
```

---

## 8. Flujo de trabajo recomendado

```
  1. AUDITORÍA INICIAL
     └─ pb_auditoria_cis_debian11.yml
        → <host>_cis_resumen.json  (% de cumplimiento inicial)
        → Identifica qué secciones fallan

  2. ANÁLISIS
     └─ Revisar JSON detalle
        → Decidir qué sanear y en qué orden
        → Prioridad sugerida:
          P1: sanea_5_1 (SSH) + sanea_5_3 (PAM)     ← FIPS crítico
          P2: sanea_3_3 (sysctl) + sanea_6_4 (auditd) ← EGSI Dom. 12/13
          P3: sanea_2_1 (servicios) + sanea_7_1 (permisos)

  3. SIMULACIÓN
     └─ pb_saneamiento_cis_debian11.yml -e "sanea_modo_prueba=true"
        → JSON con "modo_prueba": true
        → Log marcado como MODO=PRUEBA

  4. SANEAMIENTO EN LABORATORIO
     └─ pb_saneamiento_cis_debian11.yml --limit laboratorio
        → <host>_sanea_detalle.json (before/after por control)

  5. RE-AUDITORÍA EN LABORATORIO
     └─ pb_auditoria_cis_debian11.yml --limit laboratorio
        → Confirmar que % de cumplimiento subió
        → Comparar con auditoría inicial

  6. SANEAMIENTO EN PRODUCCIÓN
     └─ pb_saneamiento_cis_debian11.yml --limit servidores_epn

  7. AUDITORÍA FINAL
     └─ pb_auditoria_cis_debian11.yml --limit servidores_epn
        → Evidencia final para auditoría EGSI v2 / LOPDP
```

---

## 9. Controles no automatizables

Estos tres controles aparecen en el JSON con `"accion": "no_automatizable"`. El campo `detalle` incluye las instrucciones exactas.

### CIS 1.1.2 — Opciones de montaje en `/etc/fstab`

**Por qué:** Modificar `/etc/fstab` con opciones incorrectas puede impedir el arranque del sistema.

```bash
# Verificar montajes actuales
findmnt -J

# Editar /etc/fstab — ejemplo para /tmp:
# UUID=xxxx  /tmp  ext4  defaults,nodev,nosuid,noexec  0 2

# Probar sin reiniciar
mount -o remount /tmp

# Verificar
mount | grep /tmp
```

### CIS 1.4 — Contraseña de bootloader GRUB

**Por qué:** Requiere definir una credencial. Almacenarla en el playbook sería un riesgo de seguridad mayor que el que se intenta mitigar.

```bash
# Generar hash
grub-mkpasswd-pbkdf2
# → Copiar el hash (comienza con grub.pbkdf2.sha512...)

# Agregar en /etc/grub.d/40_custom:
# set superusers="admin"
# password_pbkdf2 admin grub.pbkdf2.sha512.10000.<hash>

# Actualizar GRUB
update-grub

# Verificar
grep -E 'superusers|password_pbkdf2' /boot/grub/grub.cfg
```

### CIS 7.2 — UIDs y GIDs duplicados

**Por qué:** La resolución de duplicados es una decisión de negocio que depende de la instalación concreta.

```bash
# Detectar UIDs duplicados
awk -F: '{print $3}' /etc/passwd | sort | uniq -d

# Detectar GIDs duplicados
awk -F: '{print $3}' /etc/group | sort | uniq -d

# Reasignar UID (reemplazar <usuario>, <uid_viejo>, <nuevo_uid>)
usermod -u <nuevo_uid> <usuario>
find / -user <uid_viejo> -exec chown <nuevo_uid> {} \;
```

---

## 10. Trazabilidad y control de acceso

### Qué queda registrado en cada ejecución

El log `logs/ejecuciones.log` responde las preguntas del EGSI v2 Dominio 18:

| Pregunta | Campo en el log |
|---|---|
| ¿Cuándo? | Timestamp ISO 8601 al inicio de línea |
| ¿Quién? | `OPERADOR=<usuario Unix del controlador>` |
| ¿Contra qué sistemas? | `NODOS=<lista de hosts>` |
| ¿Qué hizo? | Nombre del playbook + `MODO=REAL` o `MODO=PRUEBA` |
| ¿Con qué resultado? | Porcentaje de cumplimiento o remediados/fallidos/efectividad |
| ¿Dónde está la evidencia? | Rutas de los JSON generados |

### La auditoría no deja rastro en los nodos

Todas las tareas de auditoría usan `changed_when: false` y no escriben ningún archivo en los sistemas evaluados. Los únicos archivos creados son los JSON en el directorio `reportes/` del controlador Ansible.

### El saneamiento hace backup antes de modificar archivos críticos

Antes de tocar `/etc/ssh/sshd_config`, el playbook genera un backup con timestamp:

```
/etc/ssh/sshd_config.bak_2025-04-03_142205
```

Para revertir:

```bash
cp /etc/ssh/sshd_config.bak_<timestamp> /etc/ssh/sshd_config
systemctl reload sshd
```
