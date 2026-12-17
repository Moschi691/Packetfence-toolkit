# PacketFence Toolkit

Playbooks de Ansible para auditar servicios y desplegar certificados SSL wildcard de forma segura en servidores PacketFence (versiones **8.3 a 15.x**), sin depender de Python en los nodos destino.

## Estructura

```text
packetfence-toolkit/
├── .gitignore
├── README.md
├── ansible.cfg
├── inventory.example.ini
├── check_certs.yml              # Auditoria rapida de expiracion de certificados (*.crt)
├── check_pf_services.yml        # Auditoria de solo lectura (pfcmd, puertos 443/1443, SSL, Python)
├── check_pwd_and_versions.yml   # Verificacion de pf-release, permisos SSL y metadatos del cert
└── deploy_ssl.yml               # v2.0.0 - Despliegue SSL (raw + scp) con backup, validacion TLS y rollback
```

## Compatibilidad

| Sistema Operativo | Versiones PacketFence | `check_pf_services.yml` | `deploy_ssl.yml` (v2.0.0) |
| :--- | :--- | :--- | :--- |
| Debian 12 (bookworm) | 14.x – 15.x | Compatible (`raw`) | Compatible (`raw` + `scp`, sin Python remoto) |
| Rocky Linux 8 | 11.x – 13.x | Compatible (`raw`) | Compatible (`raw` + `scp`, sin Python remoto) |
| CentOS 7 | 8.3 – 10.x | Compatible (`raw`) | Compatible (`raw` + `scp`, sin Python remoto) |

- Desde **v2.0.0**, `deploy_ssl.yml` reemplaza el flujo anterior basado en módulos Python por **`ansible.builtin.raw` + `scp`**, eliminando la exigencia de Python >= 3.9 en servidores CentOS 7 y Rocky Linux 8.
- Para hosts antiguos con OpenSSH legacy, mantener los flags `PubkeyAcceptedKeyTypes=+ssh-rsa` y `HostKeyAlgorithms=+ssh-rsa` en el inventario (ver `inventory.example.ini`).

## Requisitos previos

- **Nodo de control:** `ansible-core` (>= 2.15 recomendado), `openssl` y `openssh-client` (`ssh` / `scp`).
- **Nodos destino:** acceso SSH (recomendado por llave pública), permisos `root`/`sudo`, `openssl`, `ss` y `/usr/local/pf/bin/pfcmd`.
- **`inventory.ini`** creado a partir de `inventory.example.ini` (excluido del repositorio por `.gitignore`).
- **Directorio local de certificados ACME / `lego`** (fuera del repositorio) conteniendo:
  - `<lego_domain>.crt` (certificado leaf o fullchain)
  - `<lego_domain>.issuer.crt` (cadena de CA intermedia)
  - `<lego_domain>.key` (llave privada)

## Uso

### 1. Auditoria previa de servicios y certificados

```bash
# Estado de servicios PF, puertos 443/1443, archivos SSL y Python
ansible-playbook -i inventory.ini check_pf_services.yml

# Limitar a un grupo o host puntual
ansible-playbook -i inventory.ini -e target_hosts=packetfence_modern check_pf_services.yml

# Fechas de expiracion y metadatos
ansible-playbook -i inventory.ini check_certs.yml
ansible-playbook -i inventory.ini check_pwd_and_versions.yml
```

### 2. Validación previa (`preflight_only`, solo lectura)

Antes de modificar producción, validá certificados localmente y relevá el estado del nodo destino sin hacer cambios:

```bash
LEGO_CERT_DIR=/path/to/lego/certificates \
LEGO_DOMAIN=_.example.com \
EXPECTED_SAN='*.example.com' \
ansible-playbook -i inventory.ini deploy_ssl.yml \
  -e target_hosts=pf-node-01 \
  -e preflight_only=true -K
```

### 3. Despliegue SSL en producción (`v2.0.0`)

```bash
LEGO_CERT_DIR=/path/to/lego/certificates \
LEGO_DOMAIN=_.example.com \
EXPECTED_SAN='*.example.com' \
ansible-playbook -i inventory.ini deploy_ssl.yml \
  -e target_hosts=packetfence -K
```

También podés pasar las rutas por `-e`:

```bash
ansible-playbook -i inventory.ini deploy_ssl.yml \
  -e target_hosts=pf-node-01 \
  -e lego_dir=/path/to/lego/certificates \
  -e lego_domain=_.example.com \
  -e expected_san='*.example.com' -K
```

## Variables principales (`deploy_ssl.yml`)

| Variable | Default / Variable de entorno | Descripción |
| :--- | :--- | :--- |
| `target_hosts` | *(obligatoria)* | Host o grupo del inventario |
| `lego_dir` | `$LEGO_CERT_DIR` o `/path/to/lego/certificates` | Carpeta local con los archivos del certificado |
| `lego_domain` | `$LEGO_DOMAIN` o `_.example.com` | Prefijo de nombre de `.crt`, `.issuer.crt` y `.key` |
| `expected_san` | `$EXPECTED_SAN` o `*.example.com` | SAN DNS esperado a verificar antes de desplegar |
| `min_valid_days` | `30` | Vigencia mínima restante exigida (en días) |
| `preflight_only` | `false` | Si es `true`, ejecuta solo pre-chequeos sin modificar nada |
| `ssl_dir` | `/usr/local/pf/conf/ssl` | Directorio SSL estándar de PacketFence |

## Flujo de seguridad y rollback (`deploy_ssl.yml` v2.0.0)

El playbook ejecuta en serie de a un servidor por vez (`serial: 1`):

1. **Preparación y validación local (`localhost`):** lee los archivos desde `lego_dir`, arma en `~/.cache/pfssl_<timestamp>` (`0700`/`0600`) el `server.crt` en formato **fullchain** (`leaf + intermedios`, requerido por la UI de PacketFence para validar la cadena), `server.ca-bundle`, `server.key` y `server.pem` (`server.crt + server.key`, sin duplicar intermedios). Valida coincidencia cert/key (SHA-256), vigencia mínima, SAN esperado y cadena completa con `openssl verify` antes de tocar ningún nodo remoto.
2. **Pre-chequeo remoto:** verifica `pf-release`, existencia de `pfcmd` y `openssl`, servicios SSL en estado `started` (`haproxy-portal`, `haproxy-admin`, `httpd.admin`), listeners `443`/`1443` y espacio libre.
3. **Backup previo obligatorio:** respalda `server.{crt,key,pem,ca,ca-bundle}` existentes en `/usr/local/pf/conf/ssl/backup_<timestamp>/` (`0750`, `pf:pf`).
4. **Transferencia segura (`scp`) e instalación:** sube los archivos a `/tmp/pfssl_<timestamp>` (`0700`), revalida cert/key y `server.pem` en destino e instala preservando propietario y permisos (`pf:pf`, `0644` para `.crt`/`.ca-bundle`, `0600` para `.key`/`.pem`; actualiza `server.ca` si existe).
5. **Recarga selectiva:** ejecuta `pfcmd configreload hard` y reinicia únicamente los servicios SSL que estaban `started`.
6. **Verificación TLS en vivo + rollback automático (`rescue`):** comprueba que los servicios vuelvan a `started` y que todos los listeners IPv4 TLS en `443` y `1443` (excluyendo el backend HTTP plano `127.0.0.1:1443` en PF 10.x) sirvan el mismo fingerprint SHA-256 que `server.crt`. Ante cualquier error, restaura automáticamente el backup y recarga los servicios.
7. **Limpieza automática:** elimina los directorios temporales de staging tanto en el servidor remoto como en el nodo de control.

## Seguridad

- Prohibido versionar inventarios reales (`inventory.ini`, `hosts.ini`), llaves privadas (`*.key`, `*.pem`), certificados (`*.crt`) o contraseñas en texto plano.
- Utilizar `-K` (`--ask-become-pass`) o **Ansible Vault** para credenciales de elevación de privilegios.

## Changelog

### v2.0.0
- Reemplazo del flujo basado en módulos Python por un playbook unificado `raw` + `scp` compatible con PacketFence 8.3 a 15.x sin Python remoto.
- Generación de `server.crt` en formato **fullchain** para compatibilidad con la validación de cadena de la UI de PacketFence (`pf::ssl::verify_chain`) y `server.pem` limpio (`server.crt + server.key`).
- Incorporación de pre-validación local OpenSSL (cert/key, vigencia, SAN, cadena) y modo `preflight_only`.
- Exclusión del backend HTTP plano `127.0.0.1:1443` (PF 10.x) durante la verificación TLS en vivo.
