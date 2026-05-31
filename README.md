# GameZone

## Descripción

GameZone es una aplicación móvil desarrollada en Flutter que permite a los usuarios gestionar videojuegos mediante operaciones CRUD (Crear, Leer, Actualizar y Eliminar). La aplicación incorpora autenticación de usuarios mediante Firebase Authentication y almacenamiento de datos utilizando Cloud Firestore.

Los usuarios pueden registrarse, iniciar sesión, recuperar su contraseña, verificar su correo electrónico, consultar videojuegos, administrarlos y marcarlos como favoritos.

---

## Objetivo del Proyecto

Desarrollar una aplicación móvil funcional aplicando los conceptos fundamentales de Flutter, Dart y Firebase, integrando autenticación de usuarios, persistencia de datos y una interfaz intuitiva para la gestión de videojuegos.

---

## Funcionalidades

### Gestión de Usuarios

- Registro de usuarios.
- Inicio de sesión.
- Recuperación de contraseña mediante correo electrónico.
- Verificación de correo electrónico.
- Cierre de sesión.
- Visualización de perfil de usuario.

### Gestión de Videojuegos

- Visualización de videojuegos.
- Registro de nuevos videojuegos.
- Edición de videojuegos.
- Eliminación de videojuegos.
- Consulta detallada de información de videojuegos.

### Favoritos

- Agregar videojuegos a favoritos.
- Eliminar videojuegos de favoritos.
- Almacenamiento de favoritos en Cloud Firestore.
- Recuperación automática de favoritos asociados al usuario.

### Firebase

- Firebase Authentication para la gestión de usuarios.
- Cloud Firestore para almacenamiento de información de usuarios y favoritos.

---

## Tecnologías Utilizadas

### Lenguajes

- Dart

### Framework

- Flutter

### Base de Datos y Servicios

- Firebase Authentication
- Cloud Firestore

### Herramientas de Desarrollo

- Android Studio


---

## Arquitectura del Proyecto

```text
lib/
│
├── models/
│   ├── game.dart
│   └── user.dart
│
├── screens/
│   ├── add_game_screen.dart
│   ├── detail_screen.dart
│   ├── home_screen.dart
│   ├── list_screen.dart
│   ├── login_screen.dart
│   ├── profile_screen.dart
│   └── register_screen.dart
│
├── services/
│   ├── auth_service.dart
│   ├── favorite_service.dart
│   ├── firestore_game_service.dart
│   └── game_service.dart
│
├── validators/
│   └── game_validators.dart
│
├── widgets/
│
├── firebase_options.dart
│
└── main.dart
```

---

## Firebase Authentication

La aplicación utiliza Firebase Authentication para:

- Registro de usuarios.
- Inicio de sesión.
- Recuperación de contraseña.
- Verificación de correo electrónico.
- Gestión de sesiones.

---

## Cloud Firestore

La aplicación utiliza Cloud Firestore para almacenar la información de los usuarios y sus videojuegos favoritos.

### Estructura principal

```text
users
 └── uid
      ├── nombre
      ├── apellido
      ├── username
      ├── telefono
      ├── email
      ├── tipoDocumento
      ├── numeroDocumento
      └── favoritos

---

## Autor

Martin Velásquez Posada

Institución Universitaria Pascual Bravo

Desarrollo de Aplicaciones Móviles utilizando Flutter y Firebase.

Año: 2026
