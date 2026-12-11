# Smart Fridge Recipes

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)
![Android](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-34A853?logo=android&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-Bluetooth-E7352C?logo=espressif&logoColor=white)

Aplicación Android en Java, desarrollada como **proyecto de titulación** (Tecnólogo en Desarrollo de Software, CETI). Controla el inventario de alimentos de la cocina, avisa antes de que algo caduque y sugiere recetas con lo que ya tienes para desperdiciar menos.

## Funciones

- **Inventario por zona:** alacena, refrigerador, congelador, y frutas y verduras, con alta de productos por **código de barras** (ZXing).
- **Avisos de caducidad:** notificaciones programadas en segundo plano con WorkManager.
- **«Menos sobras»:** recetas sugeridas según los productos disponibles y próximos a caducar.
- **Recetas:** alta, edición y consulta con ingredientes, pasos y fotos; recetas de la comunidad con calificaciones.
- **Plan alimenticio:** desayuno, comida y cena según el perfil del usuario, con calendario.
- **Herramientas de cocina:** temporizador, cronómetro y reloj.
- **Cuentas de usuario:** registro, inicio de sesión y recuperación de contraseña con código de verificación por correo.
- **Sensor del refrigerador:** lectura de temperatura y humedad desde un ESP32 con Arduino conectado por Bluetooth.

## Tecnologías

| Área | Herramientas |
|---|---|
| Lenguaje e interfaz | Java, XML, Material Components, ViewPager2, RecyclerView, Lottie |
| Backend | Firebase Authentication, Cloud Firestore, Realtime Database, Cloud Storage |
| Servicios | WorkManager, servicio Bluetooth (SPP), JavaMail, OkHttp |
| Imágenes y escaneo | Glide, Picasso, ZXing |
| Hardware | ESP32 y sensor de temperatura y humedad (Arduino) |

## Requisitos

- Android Studio y Android SDK 33; la app corre en Android 6.0 (API 23) o posterior.
- El módulo **Alimentos** necesita el sensor de temperatura y humedad (ESP32 con Arduino) vinculado por Bluetooth.

## Configuración

1. Crea un proyecto en Firebase, registra la app con el paquete `com.example.recipies` y coloca tu `google-services.json` en `app/`.
2. Para enviar correos de verificación, escribe en `app/src/main/java/Correo/Utils.java` una cuenta de Gmail y su [contraseña de aplicación](https://myaccount.google.com/apppasswords). No subas credenciales reales al repositorio.
