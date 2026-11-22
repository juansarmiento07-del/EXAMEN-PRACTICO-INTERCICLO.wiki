# Servicio HTTP (Apache)

## Objetivo

Implementar un servidor web utilizando Apache HTTP Server para publicar contenido web.

## Instalación

```bash
sudo dnf install httpd -y
```

## Inicio del servicio

```bash
sudo systemctl enable --now httpd
```

Verificación:

```bash
sudo systemctl status httpd
```

## Firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

## Página Web

Se creó el archivo:

```bash
sudo nano /var/www/html/index.html
```

Posteriormente se comprobó el acceso mediante:

```text
http://192.168.0.106
```

## Evidencias
<img width="975" height="390" alt="image" src="https://github.com/user-attachments/assets/f65b6af1-a233-445e-983a-bcf94760b462" />
<img width="975" height="549" alt="image" src="https://github.com/user-attachments/assets/14529f7c-511b-404f-ab8c-6ebb6fdeec28" />
<img width="711" height="450" alt="image" src="https://github.com/user-attachments/assets/94294bb5-4deb-4611-8a63-8003f040a8a0" />

