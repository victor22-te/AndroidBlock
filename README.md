# AndroidBloc
# AndroidBlock — Arquitectura de la Aplicación

## Descripción General
AndroidBlock es una aplicación Android que bloquea anuncios a nivel de sistema usando un VPN local con filtrado DNS. No requiere root.

## Arquitectura

```mermaid
graph TD
    A[Usuario abre la app] --> B[Splash: Banner Promocional]
    B --> C[Pantalla Principal]
    C --> D{¿Bloqueo activo?}
    D -->|No| E[Botón: Activar 24h]
    D -->|Sí| F[Timer countdown + Stats]
    E --> G[Solicitar permiso VPN]
    G --> H[Iniciar AdBlockVpnService]
    H --> I[Filtrado DNS en segundo plano]
    I --> J[Bloquea dominios de ads]
    J --> K[Estadísticas en tiempo real]
```

## Componentes Principales

### 1. `SplashActivity`
- Muestra banner promocional de ingeniería
- Link a página web del desarrollador
- Se muestra SIEMPRE al abrir la app

### 2. `MainActivity`
- Botón grande de activar/desactivar
- Timer de 24 horas con countdown
- Estadísticas de bloqueo
- Lista blanca de apps
- Diseño modo oscuro

### 3. `AdBlockVpnService` (VpnService)
- Crea túnel VPN local
- Intercepta consultas DNS
- Filtra dominios de publicidad
- Servicio en primer plano con notificación

### 4. `DnsPacketParser`
- Parsea paquetes DNS (UDP port 53)
- Extrae nombre de dominio de la consulta
- Genera respuestas de bloqueo (0.0.0.0)

### 5. `BlocklistManager`
- Carga listas de dominios bloqueados
- Dominios de ads de YouTube, juegos, apps
- Búsqueda optimizada con HashSet

### 6. `StatsManager`
- Cuenta anuncios bloqueados
- Persistencia con SharedPreferences
- Estadísticas por sesión y totales

### 7. `TimerManager`
- Gestión de activación de 24 horas
- AlarmManager para desactivación automática
- Persistencia del estado

### 8. `WhitelistActivity`
- Lista de apps instaladas
- Toggle para excluir del bloqueo

## Flujo de Datos DNS

```mermaid
sequenceDiagram
    participant App as Cualquier App
    participant VPN as AdBlockVPN
    participant DNS as DNS Real
    participant BL as Blocklist

    App->>VPN: Consulta DNS (ad.doubleclick.net)
    VPN->>BL: ¿Está en lista?
    BL-->>VPN: ✅ Sí, bloqueado
    VPN-->>App: Respuesta: 0.0.0.0

    App->>VPN: Consulta DNS (google.com)
    VPN->>BL: ¿Está en lista?
    BL-->>VPN: ❌ No
    VPN->>DNS: Forward consulta
    DNS-->>VPN: IP real
    VPN-->>App: IP real
```

## Listas de Bloqueo
- Dominios de Google Ads / AdSense
- Dominios de YouTube Ads
- Dominios de Facebook Ads
- Dominios de redes publicitarias móviles (AdMob, Unity Ads, etc.)
- Dominios de tracking/analytics
