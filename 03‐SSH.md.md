# Servicio SSH

## Objetivo

Configurar el servicio SSH para la administración remota del servidor mediante un puerto personalizado.

## Respaldo

```bash
sudo cp /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak
```

## Configuración

```bash
sudo nano /etc/ssh/sshd_config
```

Se modificó:

```text
Port 2222
```

## Firewall

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
sudo firewall-cmd --reload
```

## Reinicio

```bash
sudo systemctl restart sshd
```

Verificación:

```bash
sudo systemctl status sshd
```

## Prueba

Desde Windows:

```bash
ssh -p 2222 jdsarmi@192.168.0.106
```

## Evidencias
<img width="975" height="608" alt="image" src="https://github.com/user-attachments/assets/cf4d4102-1b1a-491f-8e3f-1cf6209fea6c" />
<img width="975" height="460" alt="image" src="https://github.com/user-attachments/assets/b6893c3e-7219-4d74-94bd-2d5389bccff3" />
<img width="975" height="514" alt="image" src="https://github.com/user-attachments/assets/a9b59f8e-a600-42e7-ba02-32f8f038a06e" />
<img width="975" height="432" alt="image" src="https://github.com/user-attachments/assets/0106722a-20ee-4a5b-bd53-ab93fee6a806" />
<img width="670" height="83" alt="image" src="https://github.com/user-attachments/assets/63cd0320-aebd-49d9-ac26-492fc3273339" />
