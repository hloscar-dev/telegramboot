# Telegram Boot (Spring Boot + Telegram Bot)

Proyecto en **Spring Boot** que implementa un **bot de Telegram** usando `TelegramLongPollingBot`.
El bot recibe mensajes y responde automáticamente con un texto de confirmación.

## 🧩 Tecnologías
- Java 11
- Spring Boot
- Maven
- TelegramBots (Long Polling)
- Spring Tool Suite / Spring Tools (IDE)

## 📁 Estructura del proyecto
- `src/main/java/com/sacavix/telegramboot/`
  - `TelegrambootApplication.java` (clase principal)
- `src/main/java/com/sacavix/telegramboot/service/`
  - `TelegramBoot.java` (lógica del bot)
- `src/main/resources/`
  - `application.properties`
- `pom.xml`

## ✅ Requisitos
- JDK 11 instalado
- Maven (o usar el wrapper `mvnw`)
- Un bot creado con **@BotFather** en Telegram

## 🔐 Configuración (IMPORTANTE: no subir tokens al repo)
Este proyecto debe configurar el `BOT_USERNAME` y `BOT_TOKEN` **sin escribirlos en el código**.

### Opción A: Variables de entorno (recomendado)
En tu sistema define:

- `BOT_USERNAME=tu_bot_username`
- `BOT_TOKEN=tu_token`

### Opción B: application.properties (siempre fuera de GitHub)
En `src/main/resources/application.properties`:

```properties
bot.username=tu_bot_username
bot.token=tu_token

