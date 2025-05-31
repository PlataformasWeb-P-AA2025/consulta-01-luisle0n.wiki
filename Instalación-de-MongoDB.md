Pasos de instalación de mingo 

1. Actualizar el sistema

![Captura desde 2025-05-24 15-57-56](https://github.com/user-attachments/assets/57edaa2a-a83e-4529-921e-0121116c4986)

![Captura desde 2025-05-24 15-59-00](https://github.com/user-attachments/assets/d01e3d4a-3fb3-448e-b72b-2949de11bf7b)

sudo apt update && sudo apt upgrade -y

2. Instalar herramientas necesarias

![image](https://github.com/user-attachments/assets/830a98f1-c05d-45ce-a831-d75ab593562b)

sudo apt install -y gnupg curl

3. Importar la clave GPG de MongoDB

![image](https://github.com/user-attachments/assets/4ad7cfa7-4725-4119-b10b-5bced9f60647)

curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor

4. Agregar el repositorio oficial de MongoDB

![image](https://github.com/user-attachments/assets/4091538c-d302-4e28-9ab8-278f2c3c37b7)

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

5. Actualizar los paquetes e instalar MongoDB

![Captura desde 2025-05-24 16-03-38](https://github.com/user-attachments/assets/5b1ec02b-2ef7-4902-8f65-e90337203a2f)

sudo apt install -y mongodb-org

6. Iniciar y habilitar el servicio de MongoDB

![Captura desde 2025-05-24 16-04-02](https://github.com/user-attachments/assets/144b06ba-911e-4484-a783-6a1ce91196e9)

sudo systemctl start mongod
sudo systemctl enable mongod

7. Verificar que MongoDB esté funcionando

![Captura desde 2025-05-24 16-04-16](https://github.com/user-attachments/assets/b75d8586-c692-4414-8add-140ded92176c)

sudo systemctl status mongod

 Crear un Usuario Administrador
1. Accede al shell de MongoDB:

![image](https://github.com/user-attachments/assets/f454317a-674a-4768-b6cf-a9e4012c61d2)

mongosh

2. Cambia a la base de datos de administración:

![image](https://github.com/user-attachments/assets/fd0be991-e21b-42af-96aa-eb50170a80b5)

use admin

3. Crea un usuario administrador:

![Captura desde 2025-05-24 16-14-00](https://github.com/user-attachments/assets/9f7af9ae-8221-443b-b4ba-73cda39feb50)

db.createUser({
  user: "luis",
  pwd: "2002",
  roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
})

4. Sal del shell:

exit

Comandos Básicos de MongoDB

![image](https://github.com/user-attachments/assets/012e2c3e-57ab-4e02-bc5c-7b896c847883)

mongosh -u luis -p 2002 --authenticationDatabase admin

Cambiar de base de datos:

![image](https://github.com/user-attachments/assets/f4c5ae97-cffe-47ad-897c-ea8f86d27cba)

use nombre_base_de_datos

Mostrar colecciones:

![image](https://github.com/user-attachments/assets/4a81008d-7b09-4c1c-84e5-b1bb7435feb7)

show collections

consultas 
 1: Top 10 jugadores con mayor promedio de sets ganados en 2023
estas son desde consola de visual 

![image](https://github.com/user-attachments/assets/1bd6d239-c0b3-4651-b07f-10072e89d0b4)

esta es la consulta pero en en terminal
 
![image](https://github.com/user-attachments/assets/c53d6024-f670-4033-9797-fe1fa1682fab)

2: Top 5 jugadores con más partidos ganados en 2022

![image](https://github.com/user-attachments/assets/97467a9c-3b16-4878-8ded-c8b4f057456d)

esta es la consulta pero en en terminal

![image](https://github.com/user-attachments/assets/4ec1782c-8929-4252-b596-91681d61cc2b)

Bibliografia 

https://www.cherryservers.com/blog/install-mongodb-ubuntu-2404
