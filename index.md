# Informe de Laboratorio 4.1: Plataforma HA, Balanceo de Carga y Monitoreo

**Universidad San Francisco Xavier de Chuquisaca**  
**Asignatura:** Infraestructura, Plataformas Tecnológicas y Redes (SIS313)  
**Docente:** Ing. Marcelo Quispe Ortega  
**Semestre:** 1/2026  
**Grupo:** 18  
**VLAN ID:** 118  
**Subred:** 192.168.118.0/29  

---

## Integrantes del Grupo

| Integrante | Rol | IP Asignada |
|---|---|---|
| Alumno:Castro Choque Fidel Cristian | Proxy + Monitoreo | 192.168.100.219 |
| Alumno:Emily Karen Villarpando Olmedo | Aplicación 1 (App1) | 192.168.100.220 |
| Uyuni Pachacopa Jose Luis | Aplicación 2 (App2) | 192.168.100.221 |
| Bayo Mora Jose Luis | Base de Datos (DB) | 192.168.100.222 |
---
| Integrante | Rol | VLAN IP  |
|---|---|---|
| Alumno:Castro Choque Fidel Cristian | Proxy + Monitoreo | 192.168.118.2 |
| Alumno:Emily Karen Villarpando Olmedo | Aplicación 1 (App1) | 192.168.118.3 |
| Uyuni Pachacopa Jose Luis | Aplicación 2 (App2) | 192.168.118.4 |
| Bayo Mora Jose Luis | Base de Datos (DB) | 192.168.118.5 |
| Ingeniero | gateway | 192.168.118.1 |

---
## 1. Configuración del Entorno y Red
### 1.2 Configuración de Red - VM Proxy (192.168.118.2)

**Comando:** `sudo nano /etc/netplan/50-cloud-init.yaml`

![pro](/proxy/111.PNG)

### 1.3 Configuración de Red - VM App1 (192.168.118.3)

**Comando:** `sudo nano /etc/netplan/50-cloud-init.yaml`
![pro](image-2.png)

### 1.4 Configuración de Red - VM App2 (192.168.118.4)

**Comando:** `sudo nano /etc/netplan/50-cloud-init.yaml`

![pro](/app2/Captura.PNG)

### 1.5 Configuración de Red - VM DB (192.168.118.5)

**Comando:** `sudo nano /etc/netplan/50-cloud-init.yaml`
![pro](/db/111.png)

### 1.6 Verificación de Conectividad entre VMs

**Comando ejecutado desde Proxy:**
```bash
ping -c 2 192.168.118.3
ping -c 3 192.168.118.4
ping -c 4 192.168.118.5
```
![pro](/proxy/ping.PNG)
---

## 2. Proxy Inverso y Balanceo de Carga (VM Proxy)

### 2.1 Instalación de Nginx

```bash
sudo apt update && sudo apt install nginx -y
```

### 2.2 Configuración del Balanceador

Archivo: `/etc/nginx/sites-available/default`

```nginx
upstream loadbalancer {
    server 192.168.118.3:3000;
    server 192.168.118.4:3000;
}

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://loadbalancer;
    }
}
```
![pro](/proxy/3.PNG)
### 2.3 Verificación de Nginx

**Comando:** `sudo nginx -t`

![pro](/proxy/4.PNG)
## 3. Servidores de Aplicaciones (App1 y App2)
### App1
## 1. Conexión Inicial mediante Servidor Proxy
Se establece una conexión segura de salto hacia el enrutador principal para poder alcanzar la red interna del laboratorio.
```bash
ssh usrproxy@201.131.45.42
1234abcd.$
```

![alt text](image.png)

## 2. Acceso Remoto al Servidor de Aplicaciones (App 1)
Una vez dentro de la red, se accede vía SSH al nodo destino para iniciar su configuración como servidor web.

```bash
ssh admin220@192.168.100.220
```

![alt text](image-1.png)

## 3. Configuración de Interfaces de Red y Segmentación VLAN
Se modifica el archivo Netplan para asignar una IP estática interna (192.168.118.3) y aislar el tráfico dentro de la VLAN 118 correspondiente al grupo.

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

```bash
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      optional: true
      addresses:
      - "192.168.100.220/24"
  vlans:
    vlan118:
      id: 118
      link: ens18
      addresses:
        - "192.168.118.3/29"
      nameservers:
        addresses:
        - 8.8.8.8
      routes:
        - to: default
          via: 192.168.118.1
```
![alt text](image-2.png)



## 4. Aplicación y Validación de Reglas de Red
Se ejecuta una prueba de la nueva configuración de red para asegurar que los cambios se apliquen correctamente sin interrumpir la conexión SSH actual.

```bash
sudo netplan try 
```
![alt text](image-3.png)

## 5. Instalación del Servicio Web (Nginx)
Se actualiza el índice de repositorios del sistema y se procede con la instalación del servidor web Nginx.
```bash
sudo apt update
sudo apt install nginx -y
Actualiza el sistema e instala el servidor web:
```

![alt text](image-4.png)

## 6. Estructuración del Directorio Web Raíz
Se crea la estructura de carpetas necesaria para alojar los archivos del dominio específico asignado al servidor.
```bash
sudo mkdir -p /var/www/vlan118-app.rootcode.com.bo
```
![alt text](image-5.png)

## 7. Creación de la Interfaz Principal (index.html)
Se abre el editor de texto para redactar el documento HTML base que los clientes visualizarán al acceder al dominio.
```bash
sudo nano /var/www/vlan118-app.rootcode.com.bo/index.html
```
![alt text](image-6.png)

## 8. Configuración del Virtual Host (Bloque de Servidor)
Se definen las reglas de enrutamiento para que Nginx vincule el tráfico dirigido a vlan118-app.rootcode.com.bo con su respectivo directorio local.
```bash
sudo nano /etc/nginx/sites-available/vlan118-app.rootcode.com.bo
```

![alt text](image-7.png)

## 9. Habilitación del Sitio y Aplicación de Cambios
Se crea un enlace simbólico para activar el dominio, se verifica la sintaxis del archivo de configuración y se reinicia el servicio para aplicar las nuevas directivas.


```bash
sudo ln -s /etc/nginx/sites-available/vlan118-app.rootcode.com.bo /etc/nginx/sites-enabled/
```
Verificar que no haya errores de sintaxis (debería decir "syntax is ok"):
```bash
sudo nginx -t
```
![alt text](image-8.png)

## 10. Habilitación del Sitio y Aplicación de Cambios
Se crea un enlace simbólico para activar el dominio, se verifica la sintaxis del archivo de configuración y se reinicia el servicio para aplicar las nuevas directivas.
```bash
sudo systemctl restart nginx
```
![alt text](image-9.png)

## 11. Verificación del Estado del Servicio
Se comprueba que Nginx se encuentre en estado activo (running) y escuchando peticiones.
```bash
systemctl status nginx
```
![alt text](image-10.png)

## 12. Simulación de Petición HTTP Local
Se realiza una consulta directa al localhost para confirmar que el servidor responde correctamente entregando el código HTML configurado.
```bash
curl http://127.0.0.1
```
![alt text](image-11.png)

## 13. Instalación del Entorno de Ejecución Node.js

Se instala Node Version Manager (NVM) para administrar versiones de Node.js dentro del servidor y preparar el entorno para ejecutar aplicaciones backend.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

![alt text](image-12.png)


Posteriormente, se carga NVM en la sesión actual de terminal.

```bash
\. "$HOME/.nvm/nvm.sh"
```

![alt text](image-13.png)

## 14. Instalación de Node.js y NPM

Se instala la versión 22 de Node.js junto con el gestor de paquetes NPM.

```bash
nvm install 22
```
![alt text](image-14.png)

Se verifica correctamente la instalación de Node.js y NPM.

```bash
node -v 
```

![alt text](image-15.png)

```bash
npm -v
```

![alt text](image-16.png)

## 15. Instalación del Administrador de Procesos PM2

Se instala PM2 de manera global para gestionar la ejecución persistente de aplicaciones Node.js en segundo plano.

```bash
npm install pm2@latest -g
```

![alt text](image-17.png)

Verificación de instalación:

```bash
pm2 --version
```

![alt text](image-18.png)

## 16. Creación del Directorio de Aplicaciones

Se crea un directorio destinado al almacenamiento y organización de las aplicaciones desplegadas en el servidor.

```bash
mkdir ~/apps && cd ~/apps
```

![alt text](image-19.png)

## 17. Clonación del Proyecto Backend

Se descarga el proyecto API REST desde el repositorio remoto GitHub para su posterior configuración y ejecución.

```bash
git clone https://github.com/marceloquispeortega/api-restful-crud-movies app1_3001
```

![alt text](image-20.png)

## 18. Instalación de Dependencias del Proyecto

Se accede al directorio de la aplicación y se instalan todas las dependencias necesarias definidas en el proyecto Node.js.

```bash
cd ~/apps/app1_3001 && npm install
```

![alt text](image-21.png)

## 19. Configuración de Variables de Entorno

Se crea el archivo `.env` a partir del archivo de ejemplo proporcionado por el proyecto.

```bash
cp .env.example .env
```

![alt text](image-22.png)

Posteriormente, se edita el archivo para configurar los parámetros de conexión hacia la base de datos.


```bash
nano .env
```

```bash
PORT=3001
DB_HOST=192.168.118.5
DB_USER=usr_movies
DB_PASSWORD=secret
DB_NAME=db_movies
```
![alt text](image-23.png)

## 20. Ejecución Temporal de la Aplicación

Una vez disponible la base de datos, se ejecuta manualmente la aplicación para verificar su funcionamiento inicial.

```bash
cd ~/apps/app1_3001 && node app.js
```
![alt text](image-24.png)

## 21. Ejecución Persistente mediante PM2

Se registra la aplicación dentro de PM2 para mantenerla activa incluso después de reinicios o cierres de sesión.

```bash
cd ~/apps/app1_3001 && pm2 start app.js --name app1_3001
```

![alt text](image-25.png)

## 22. Configuración de Inicio Automático

Se habilita PM2 para iniciar automáticamente junto con el sistema operativo.

```bash
pm2 startup
```
![alt text](image-26.png)

El sistema genera un comando adicional que debe copiarse y ejecutarse con privilegios administrativos.

![alt text](image-27.png)

Finalmente, se guardan los procesos registrados para conservar la configuración actual.

```bash
pm2 save
``` 

 ![alt text](image-28.png)


###  Instalación de Node.js y PM2

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 22
npm install pm2@latest -g
```

**Verificación:**
```bash
node -v
npm -v
pm2 --version
```
![pro](/app2/3.PNG)
### 3.2 Clonado del Repositorio

```bash
mkdir ~/apps && cd ~/apps
git clone https://github.com/marceloquispeortega/api-restful-crud-movies app2_3002
cd ~/apps/app2_3002 && npm install
```
![pro](/app2/6.PNG) 

### 3.4 Variables de Entorno - App2 (192.168.118.4)

Archivo: `~/apps/app2_3002/.env`

```env
PORT=3002
DB_HOST=192.168.118.5
DB_USER=usr_movies
DB_PASSWORD=secret
DB_NAME=db_movies
```
![pro](/app2/8.PNG)
### 3.5 Prueba Manual de las Aplicaciones

```bash
cd ~/apps/app2_3002 && node app.js
```
![pro](/app2/9.PNG)
Resultado esperado:
```
Servidor ejecutándose en el puerto 3001
Conexión a MariaDB exitosa. Pool creado y probado.
```

### 3.6 Lanzamiento con PM2

```bash
cd ~/apps/app2_3002 && pm2 start app.js --name app2_3002
pm2 startup
pm2 save
```

**Comando:** `pm2 status`

![pro](/app2/10.PNG)
![pro](/app2/11.PNG)
---


## 4. Base de Datos (VM DB - 192.168.118.5)

### 4.1 Instalación de MariaDB

```bash
sudo apt install mariadb-server -y
sudo mysql_secure_installation
sudo systemctl status mariadb
```
![pro](/db/10.jpeg)

### 4.2 Configuración de Acceso Remoto

Archivo: `/etc/mysql/mariadb.conf.d/50-server.cnf`

```
bind-address = 192.168.118.5
```

### 4.3 Creación de Base de Datos y Usuario

```sql
CREATE DATABASE db_movies;
CREATE USER 'usr_movies'@'192.168.118.3' IDENTIFIED BY 'secret';
CREATE USER 'usr_movies'@'192.168.118.4' IDENTIFIED BY 'secret';
GRANT ALL PRIVILEGES ON db_movies.* TO 'usr_movies'@'192.168.118.3';
GRANT ALL PRIVILEGES ON db_movies.* TO 'usr_movies'@'192.168.118.4';
FLUSH PRIVILEGES;
```
![pro](/db/7.jpeg)

### 4.4 Creación de Tabla e Inserción de Datos

```sql
USE db_movies;

CREATE TABLE movies (
    id serial PRIMARY KEY,
    title character varying(150) NOT NULL,
    year integer,
    UNIQUE(title)
);

INSERT INTO movies (title, year) VALUES
    ('Inception', 2010),
    ('The Matrix', 1999),
    ('Pulp Fiction', 1994),
    ('The Dark Knight', 2008),
    ('Eternal Sunshine of the Spotless Mind', 2004),
    ('Forrest Gump', 1994),
    ('Fight Club', 1999),
    ('The Godfather', 1972),
    ('Interstellar', 2014),
    ('Parasite', 2019);
```

![pro](/db/6.jpeg)
### 4.5 Verificación de Datos

```sql
SELECT * FROM db_movies.movies;
```

> 📸 **[CAPTURA: SELECT * FROM movies mostrando los 10 registros]**

### 4.6 Hardening UFW - DB

```bash
sudo ufw allow from 192.168.118.3 to any port 3306
sudo ufw allow from 192.168.118.4 to any port 3306
sudo ufw enable
sudo ufw status
```
---

## 5. Pruebas de Balanceo de Carga

### 5.1 Prueba desde el Proxy

```bash

curl http://192.168.118.2
curl http://192.168.118.2
curl http://192.168.118.2
```
![pro](/proxy/lanceo3.PNG)

### 5.2 Prueba desde la Web

Acceso a: `https://vlan118-app.rootcode.com.bo/movies`
![pro](/proxy/lanceo2.PNG)
![pro](/proxy/lanceo1.PNG)
## 6. Monitoreo con Prometheus y Grafana

### 6.1 Instalación de Node Exporter en todas las VMs

```bash
# En App1, App2 y DB
sudo apt install prometheus-node-exporter -y
curl http://localhost:9100/metrics
```


### 6.2 Instalación y Configuración de Prometheus (Proxy)

```bash
sudo apt install prometheus prometheus-node-exporter -y
```

Archivo: `/etc/prometheus/prometheus.yml`

```yaml
scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-proxy'
    static_configs:
      - targets: ['192.168.118.2:9100']

  - job_name: 'node-app1'
    static_configs:
      - targets: ['192.168.118.3:9100']

  - job_name: 'node-app2'
    static_configs:
      - targets: ['192.168.118.4:9100']

  - job_name: 'node-db'
    static_configs:
      - targets: ['192.168.118.5:9100']
```

```bash
sudo systemctl restart prometheus
sudo systemctl status prometheus
```
![pro](/proxy/14.PNG)
![pro](/proxy/15.PNG)
![pro](/proxy/16.PNG)
### 6.3 Instalación de Grafana (Proxy)

```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
sudo apt update && sudo apt install grafana -y
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

```bash
sudo systemctl status grafana-server
```
![pro](/proxy/12.PNG)
![pro](/proxy/13.PNG)

### 6.4 Configuración de Datasource en Grafana

- URL de acceso: `https://vlan118-monitoring.rootcode.com.bo`
- Datasource: Prometheus → URL: `http://192.168.118.2:9090`
![pro](/proxy/16.PNG)

### 6.5 Dashboards Importados

- **Dashboard ID 1860** - Node Exporter Full

![pro](/proxy/grafana.PNG)
![pro](/proxy/grafa1.PNG)
![pro](/proxy/grafa2.PNG)


## 8. Conclusiones

La implementación de esta arquitectura de Alta Disponibilidad permitió comprender en profundidad los siguientes conceptos:

**Balanceo de Carga:** Nginx actúa como proxy inverso distribuyendo el tráfico entre App1 (puerto 3000) y App2 (puerto 3000) mediante el algoritmo round-robin. Se verificó que al detener una de las instancias, el balanceador redirige automáticamente todo el tráfico a la instancia disponible, garantizando la continuidad del servicio.

**Segregación de Servicios:** La separación de roles en VMs independientes (Proxy, App1, App2, DB) permite mayor seguridad y escalabilidad. La base de datos solo acepta conexiones desde las IPs de las aplicaciones gracias a la configuración de UFW y los permisos de MariaDB.

**Monitoreo con Prometheus y Grafana:** La integración de Node Exporter en todas las VMs permite a Prometheus recolectar métricas del sistema operativo (CPU, memoria, disco, red) de forma centralizada. Grafana visualiza estas métricas en dashboards interactivos, facilitando la detección de problemas. Se observó que las métricas históricas se conservan por defecto 15 días, lo que es útil para análisis de tendencias.

**VLANs como segmentación de red:** La asignación de una VLAN exclusiva (ID 118) para el Grupo 18 garantiza el aislamiento del tráfico respecto a otros grupos, simulando un entorno real de centro de datos.

**Gestión de procesos con PM2:** PM2 garantiza que las aplicaciones Node.js se mantengan activas ante fallos y se reinicien automáticamente tras un reinicio del servidor, siendo fundamental para entornos de producción.

---