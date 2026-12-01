# UP04 - Despliegue de aplicaciones: servidores FTP

Repositorio de la unidad 4 de Despliegue de aplicaciones web (2º DAW).

- `01-introduccion-a-ftp`: FileZilla con un servidor público, servidor ProFTPD en Docker (Alpine), Dockerfile y docker-compose.
- `02-seguridad-en-ftp`: servidores FTPS explícito y SFTP con ProFTPD, imágenes con `docker commit` y compose con los tres servidores y NGINX.

Las claves privadas (`*.key`, `ssh_host_*_key`) no se suben: se generan en local con `openssl` y `ssh-keygen`.
