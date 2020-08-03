Lo que tendria que ser es:

    Que el addhost2domain.brin.pc2linux.com ES este en el subdominio que hace el update / create / remove
    Que addhost2domain.brin.pc2linux.com sea solo IPv6
    Que el name server autoritativo para brin.pc2linux.com haga un wget del tempFile.txt desde addhost2domain

1) y 3) sean servidores aparte.
La delegación del brin.pc2linux.com sea a nsbrin.pc2linux.com AAAA a la IP del ns.brin.pc2linux.com

El acceso a la URL para agregar tu host con IPv6 es(hostname es el nombre del host que vamos a registrar)

    Ejecutando: http://addhost2domain.brin.pc2linux.com/?hostname
    Te agrega el host hostname al dominio brin.pc2linux.com

El index.php genera un temp.txt desde php esto esta ahora en Host180.brin.pc2linux.com

Luego hay un cron que lee este temp.txt y lo actualiza en el /var/named/brin.pc2linux.com.zone y reinciia el bind esto esta ahora en tektonic-cloud.pc2linux.com (brin.pc2linux.com)

Esto corre cada una hora.
