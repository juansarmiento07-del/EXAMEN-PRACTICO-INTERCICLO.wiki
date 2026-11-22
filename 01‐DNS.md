# Servicio DNS (BIND)

## Objetivo

Implementar un servidor DNS utilizando BIND para resolver el dominio **sarmiento.lab** dentro de la red local.

## Instalación

```bash
sudo dnf install bind bind-utils -y
```

## Configuración

Archivo principal:

```bash
sudo nano /etc/named.conf
```

Se agregó la zona:

```text
zone "sarmiento.lab" IN {
    type master;
    file "sarmiento.lab.zone";
};
```

Archivo de zona:

```bash
sudo nano /var/named/sarmiento.lab.zone
```

Se configuraron los registros SOA, NS y A para:

- ns.sarmiento.lab
- [www.sarmiento.lab](http://www.sarmiento.lab/)
- ssh.sarmiento.lab

## Validación

```bash
sudo named-checkzone sarmiento.lab /var/named/sarmiento.lab.zone
```

Resultado:

```text
OK
```

## Inicio del servicio

```bash
sudo systemctl enable --now named
```

Verificación:

```bash
sudo systemctl status named
```

## Prueba

```bash
dig @127.0.0.1 www.sarmiento.lab
```

Resultado esperado:

```text
ANSWER SECTION:
www.sarmiento.lab. IN A 192.168.0.106
```

## Evidencias
<img width="975" height="319" alt="image" src="https://github.com/user-attachments/assets/110283e0-dc14-4385-98ca-17e0752ddc52" />
<img width="759" height="569" alt="image" src="https://github.com/user-attachments/assets/4c473811-738e-469b-871a-6ac7c28040a1" />
<img width="805" height="83" alt="image" src="https://github.com/user-attachments/assets/acbb610a-6d61-4e8b-b54d-356b3c612f75" />
<img width="975" height="217" alt="image" src="https://github.com/user-attachments/assets/0820fc9b-6494-43b2-bffd-e1cc27eb8e93" />
<img width="975" height="751" alt="image" src="https://github.com/user-attachments/assets/31ee74a4-0e77-431f-a856-875620773363" />

