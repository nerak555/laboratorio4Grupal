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