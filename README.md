# Chatsito

Sistema de chat colaborativo en tiempo real utilizando WebSocket.

## Características

- Comunicación en tiempo real mediante WebSocket
- Múltiples conexiones simultáneas
- Autenticación con Google OAuth
- Opción de ingreso como invitado
- Historial de mensajes persistente
- Interfaz web moderna
- Notificaciones de conexión/desconexión

## Stack Tecnológico

- Backend: Node.js + ws
- Frontend: HTML5 + CSS3 + JavaScript (vanilla)
- Base de Datos: SQLite
- Autenticación: Google OAuth + Invitados

## Instalación

```bash
npm install
```

## Ejecución

```bash
npm start
```

El servidor se iniciará en `http://localhost:3000` y mostrará automáticamente la IP local para conexiones remotas.

### Uso

1. Abrir `http://localhost:3000` en el navegador
2. Iniciar sesión con Google o ingresar como invitado
3. Enviar mensajes en tiempo real

Para conexiones remotas, usar la IP local mostrada al iniciar el servidor.

## Estructura del Proyecto

```
chatsito/
├── server.js          # Servidor WebSocket
├── database.js        # Manejo de SQLite
├── package.json       # Dependencias del proyecto
├── chat.db            # Base de datos SQLite (se crea automáticamente)
├── public/
│   ├── index.html     # Interfaz del cliente
│   ├── style.css      # Estilos CSS
│   └── client.js      # Lógica del cliente WebSocket
└── README.md          # Esta documentación
```

## Notas

- La base de datos se crea automáticamente
- Los mensajes persisten entre sesiones
- Compatible con conexiones remotas
