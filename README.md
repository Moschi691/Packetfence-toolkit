# PacketFence Toolkit

Playbooks de Ansible para auditar servicios y desplegar certificados SSL wildcard de forma segura e idempotente en servidores PacketFence (versiones 8.3 a 15.x).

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
└── deploy_ssl.yml               # Despliegue SSL con backup previo, validacion TLS y rollback
```

## Compatibilidad

| Sistema Operativo | Versiones PacketFence | `check_pf_services.yml` | `deploy_ssl.yml` |
| :--- | :--- | :--- | :--- |
| Debian 12 (bookworm) | 14.x – 15.x | Compatible (`raw`) | Compatible (`/usr/bin/python3`) |
| Rocky Linux 8 | 11.x – 13.x | Compatible (`raw`) | Requiere `python39` (`/usr/bin/python3.9`) |
| CentOS 7 | 8.3 – 10.x | Compatible (`raw`) | Requiere Python >= 3.9 con `ansible-core` moderno |

- `check_pf_services.yml` utiliza el modulo `raw`, por lo que funciona sin dependencias de Python en los nodos destino.
- Para hosts antiguos con OpenSSH legacy, mantener los flags `PubkeyAcceptedKeyTypes=+ssh-rsa` y `HostKeyAlgorithms=+ssh-rsa` en el inventario (ver `inventory.example.ini`).

## Requisitos previos

- Entorno Ansible (`ansible-core` >= 2.15 recomendado) y OpenSSL en el nodo de control.
- `inventory.ini` creado a partir de `inventory.example.ini` (excluido del repositorio por `.gitignore`).
- Llaves privadas SSL y credenciales cifradas mediante **Ansible Vault** (`ansible-vault encrypt`).

## Uso

### 1. Auditoria previa de servicios y listeners SSL

Ejecuta un relevamiento de solo lectura sobre version de PacketFence, estado de servicios (`pfcmd`), archivos en `/usr/local/pf/conf/ssl/`, listeners en puertos `443`/`1443` y binarios Python disponibles:

```bash
ansible-playbook -i inventory.ini check_pf_services.yml
```

Para limitar a un grupo o host puntual:

```bash
ansible-playbook -i inventory.ini -e target_hosts=packetfence_modern check_pf_services.yml
```

Para auditar fechas de expiracion de certificados (`/etc/stunnel` y `/usr/local/pf/conf/ssl`) o inspeccionar version y metadatos del certificado activo:

```bash
ansible-playbook -i inventory.ini check_certs.yml
ansible-playbook -i inventory.ini check_pwd_and_versions.yml
```

### 2. Despliegue de certificado SSL

```bash
ansible-playbook -i inventory.ini deploy_ssl.yml \
  -e local_cert=files/certs/wildcard.crt \
  -e local_key=files/certs/wildcard.key \
  -e local_ca_bundle=files/certs/ca-bundle.crt \
  --ask-vault-pass
```

## Flujo de seguridad y rollback (`deploy_ssl.yml`)

1. **Validacion local**: verifica con OpenSSL en `localhost` que `local_cert` y `local_key` comparten la misma llave publica antes de conectar a los servidores.
2. **Deteccion del entorno**: identifica version de PacketFence (`pf-release`, `rpm` o `dpkg`), presencia de `pfcmd`, servicios SSL en estado `started` (`haproxy-portal`, `haproxy-admin`, `httpd.admin`) y existencia de `server.ca` legacy.
3. **Guarda de cadena intermedia**: exige `local_ca_bundle` cuando hay servicios de PacketFence activos (`allow_missing_ca_bundle: false`).
4. **Backup previo**: respalda los archivos existentes (`server.crt`, `server.key`, `server.pem`, `server.ca`, `server.ca-bundle`) en `/usr/local/pf/conf/ssl/backup_<timestamp>/`.
5. **Despliegue y validacion OpenSSL**: copia `server.crt` (`0644`), `server.key` (`0600`, `no_log: true`), `server.ca-bundle` / `server.ca` (`0644`) y genera `server.pem` (`0600`, `no_log: true`) validandolo con `openssl x509`, `openssl pkey` y `openssl pkcs7` antes de moverlo a destino.
6. **Recarga selectiva**: ejecuta `pfcmd configreload hard` y reinicia unicamente los servicios SSL que estaban `started` (o recarga `apache2`/`httpd` como fallback en entornos sin servicios PF activos).
7. **Verificacion TLS en vivo + rollback**: detecta los listeners IPv4 en `443` y `1443`, verifica con `openssl s_client` que el fingerprint SHA-256 servido coincide con `server.crt` y, ante cualquier fallo, el bloque `rescue` restaura el backup y recarga los servicios automaticamente.
