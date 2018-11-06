# Diagrama del flujo de páginas de registración y activación de usuarios

![](https://i.imgur.com/xYzBuNg.jpg)

![](https://i.imgur.com/DD1ljaS.jpg)

# Diagrama del flujo de estados de usuarios

![](https://i.imgur.com/J4jjWxT.jpg)

* **Pasa a ACTIVO cuando se crea el usuario (Por un admin o usuario)**
* **De ACTIVO a INACTIVO cuando se inhabilita un usuario**
* **De ACTIVO a ELIMINADO cuando un admin elimina un usuario**
* **De INACTIVO a ELIMINADO cuando un admin elimina un usuario inhabilitado**

# Diagrama del flujo de páginas de login

![](https://i.imgur.com/eRzv3Ft.jpg)

* **De /Inicio a /Login si no esta logeado , Registrado**
* **De /Login a /inicio si los datos de registracion o logeo son correctos**
* **De /Grupos a /Login si no esta logeado**
* **De /Login a /Grupos si los datos son correctos**
* **De /Login a /Login si los datos no son correctos**




