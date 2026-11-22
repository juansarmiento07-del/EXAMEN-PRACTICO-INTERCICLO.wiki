
# Entorno Base

## Objetivo

Preparar el entorno de trabajo para la implementación de los servicios de red en CentOS Stream 10, asegurando una configuración adecuada del sistema operativo, nombre del servidor y conectividad.

## Configuración del Hostname

Se configuró el nombre del servidor con el objetivo de identificar el equipo dentro de la red.

**Comando utilizado**

```bash
sudo hostnamectl set-hostname srv-sarmiento
```

**Verificación**

```bash
hostnamectl

---

## Verificación de la Dirección IP

Se verificó la dirección IP asignada al servidor para garantizar la conectividad de la red.

**Comando utilizado**

```bash
hostname -I
```

**Resultado esperado**

La dirección IP del servidor es:

```text
192.168.0.106
```

**Evidencia**

<img width="975" height="202" alt="image" src="https://github.com/user-attachments/assets/5b2ddae9-e25a-4629-a9a4-58576445178c" />


---

## Verificación de Conectividad

Se comprobó la conectividad con Internet mediante el envío de paquetes ICMP.

**Comando utilizado**

```bash
ping -c 4 8.8.8.8
```

**Evidencia**

<img width="953" height="689" alt="image" src="https://github.com/user-attachments/assets/4de7d165-99d5-4e8f-a83c-fa392d332627" />


---

## Respaldo de Archivos

Antes de modificar la configuración del sistema se creó un directorio para almacenar copias de seguridad.

**Comandos utilizados**

```bash
sudo mkdir -p /root/backups_interciclo
```

**Conclusión**

El entorno base quedó preparado correctamente para la instalación y configuración de los servicios DNS, HTTP y SSH.