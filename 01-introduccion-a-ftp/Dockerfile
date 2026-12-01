FROM alpine:latest

# instalo proftpd
RUN apk update && apk add --no-cache proftpd

# usuario ftpuser sin shell y con contraseña ftpuser (solo para pruebas)
RUN adduser -D -h /home/ftpuser -s /bin/false ftpuser \
    && echo "ftpuser:ftpuser" | chpasswd \
    && chown -R ftpuser:ftpuser /home/ftpuser

# carpetas que necesita proftpd en alpine
RUN mkdir -p /run/proftpd /var/run/proftpd /var/log/proftpd \
    && chmod 755 /run/proftpd /var/run/proftpd

COPY ./ftp/conf/proftpd.conf /etc/proftpd/proftpd.conf

EXPOSE 21
EXPOSE 21000-21010

CMD ["proftpd", "-n"]
