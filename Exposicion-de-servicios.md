Como servicio testigo se instalara un servidor de DokuWiki obtenido del catalogo de Rancher, este expone una wiki a traves del puerto 80 del contenedor.

Para acceder a DokuWiki se utilizara el servicio de load balancer que brinda rancher, que esta basado en HAproxy.
Para proveer alta disponibilidad del balanceador se utilizara el stack keepalived del catalogo de rancher.

## Utilizacion de keepalived 
Se utilizara del catalogo de rancher el stack de keepalived, y se setean los parametros necesarios. En la capeta [keepalived](../tree/master/balancer/keepalived) del repositorio se encuentra un ejemplo de las configuraciones utilizadas para instanciar el *stack*. [FALTA EXPLICAR IP FLOTANTE]

## Utilizacion de Rancher LB 
Se inicializa el balanceador desde la interfaz de rancher y se configuran las reglas. En [haproxy](../tree/master/balancer/haproxy) se encuentran las configuraciones de ejemplo del balanceador para exponer el servicio de DokuWiki a traves del puerto 7000 [FALTA EXPLICAR LABELS EN HOSTS]