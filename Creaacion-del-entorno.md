### Instalacion del rancher server
Seguir este [Tutorial](https://rancher.com/docs/rancher/v1.6/en/installing-rancher/installing-server)

### Requerimientos del host:
- Sistema operativo Linux(cualquiera)
- Docker instalado: debe estar en una version compatible al maestro a donde se va a asociar, esto se puede chequear en [Supported Docker Versions](https://rancher.com/docs/rancher/v1.6/en/hosts/#supported-docker-versions). 

### Instalacion del Nodo
- En la interfaz grafica de rancher se debe indicar agregar host y copiar el fragmento de codigo que se indica en el host a agregar.
- Este descarga una imagen de docker llamada rancher agent, que un vez corriendo se comunica con el rancher server y comienza a descargar las imagenes de los servicios de infraestructura, entr los cuales se encuentran:
    -   DNS
    -   CNI driver
    -   IP Sec
    -   Network Manager
    -   Metadata
    -   HealthCheck
    -   Scheduler(1 instancia por environment)
- Una vez iniciados y en buen estado los servicios de infraestructura, se puede utlizar el nodo para despliegues
