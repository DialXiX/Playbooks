# Auditoría CIS Debian 11 — Playbook de Cumplimiento
## TIC · EPN · Automatización de Cumplimiento basado en Controles CIS

---

## Estructura de carpetas

```
auditoria_cis/
├── pb_auditoria_cis_debian11.yml   ← Playbook principal (solo lectura)
├── inventario.ini                  ← Inventario de nodos objetivo
├── group_vars/
│   └── all.yml                     ← Variables globales y usuarios autorizados
├── reportes/                       ← (creada en tiempo de ejecución)
│   ├── <host>_cis_resumen_<ts>.json
│   └── <host>_cis_detalle_<ts>.json
├── logs/                           ← (creada en tiempo de ejecución)
│   └── ejecuciones.log             ← Log acumulativo de trazabilidad
└── README.md
```

---

## Uso

```bash
# Auditoría completa sobre todos los nodos
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini

# Solo una sección (ej: SSH)
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini --tags cis_5_1

# Solo nodos de laboratorio
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini --limit laboratorio

# Modo verbose para depuración
ansible-playbook pb_auditoria_cis_debian11.yml -i inventario.ini -v
```

---

## Salidas generadas

### 1. `reportes/<host>_cis_resumen_<timestamp>.json`
Resumen ejecutivo por nodo. Incluye:
- Metadatos de la ejecución (usuario, timestamp, nodos)
- Porcentaje global de cumplimiento y estado (PASS / WARN / FAIL)
- Conteo de controles cumplidos vs. no cumplidos por sección

```json
{
  "meta": {
    "playbook":         "pb_auditoria_cis_debian11.yml",
    "benchmark":        "CIS Debian Linux 11 Benchmark v2.0.0",
    "execution_user":   "dpomboza",
    "execution_ts_iso": "2025-04-03T14:22:05Z",
    "nodes_in_run":     "lab-debian01, lab-debian02"
  },
  "host": { ... },
  "compliance_summary": {
    "total_controls":       87,
    "compliant_controls":   54,
    "noncompliant_controls":33,
    "compliance_pct":       62.07,
    "status":               "WARN"
  },
  "sections": { ... }
}
```

### 2. `reportes/<host>_cis_detalle_<timestamp>.json`
Detalle completo de cada control evaluado, organizado por sección CIS.
Útil para identificar exactamente qué falló y en qué nodo.

### 3. `logs/ejecuciones.log`
Log acumulativo de todas las ejecuciones. **No se borra entre corridas.**
Cada línea registra:

```
2025-04-03T14:22:05Z | PLAYBOOK=pb_auditoria_cis_debian11.yml | OPERADOR=dpomboza | NODOS=lab-debian01, lab-debian02 | RESULTADOS=62.07 / 71.43% | ARCHIVOS_REPORTE=reportes/lab-debian01_cis_resumen_2025-04-03_142205.json, ...
```

---

## Trazabilidad y control de acceso

El log `logs/ejecuciones.log` responde a las preguntas de auditoría:

| Pregunta | Campo en el log |
|---|---|
| ¿Cuándo se ejecutó? | `timestamp ISO 8601` |
| ¿Quién lo ejecutó? | `OPERADOR=<usuario Unix del controlador>` |
| ¿Contra qué nodos? | `NODOS=...` |
| ¿Cuál fue el resultado? | `RESULTADOS=...%` |
| ¿Dónde está la evidencia? | `ARCHIVOS_REPORTE=...` |

Los usuarios autorizados se gestionan en `group_vars/all.yml` bajo `auditores_autorizados`.
El playbook **no modifica** ningún archivo en los nodos auditados (solo lectura).

---

## Tags disponibles

| Tag | Sección CIS |
|---|---|
| `cis_1_1_1` | Módulos de filesystem deshabilitados |
| `cis_1_1_2` | Particiones y opciones de montaje |
| `cis_1_3`   | AppArmor |
| `cis_1_4`   | Bootloader (GRUB) |
| `cis_1_5`   | Process Hardening |
| `cis_1_6`   | Banners de login |
| `cis_2_1`   | Servicios de servidor innecesarios |
| `cis_2_2`   | Paquetes de cliente no deseados |
| `cis_2_3`   | Sincronización de tiempo (NTP) |
| `cis_2_4`   | Cron / Job Schedulers |
| `cis_3_1`   | Dispositivos de red (WiFi/BT) |
| `cis_3_2`   | Módulos de kernel de red |
| `cis_3_3`   | Parámetros sysctl de red |
| `cis_4`     | Firewall (UFW) |
| `cis_5_1`   | Servidor SSH |
| `cis_5_2`   | Sudo |
| `cis_5_3`   | PAM |
| `cis_5_4`   | Cuentas y entorno de usuario |
| `cis_6_1`   | AIDE (integridad del sistema) |
| `cis_6_2`   | Journald / Logging |
| `cis_6_4`   | Auditd |
| `cis_7_1`   | Permisos de archivos del sistema |
| `cis_7_2`   | Usuarios y grupos locales |
| `resumen`   | Cálculo de cumplimiento global |
| `reporte`   | Generación de archivos JSON |
