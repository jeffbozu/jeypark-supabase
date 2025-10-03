# Jeypark - Supabase Backend

## 🚀 Descripción

Backend principal del sistema Jeypark de parquímetros inteligentes. Proporciona todas las APIs, base de datos, autenticación y funciones serverless necesarias para el ecosistema completo.

## 📁 Estructura

```
jeypark-supabase/
├── docs/                    # Documentación completa
├── shared/                  # Código compartido entre proyectos
│   ├── types/              # Interfaces TypeScript
│   ├── constants/          # Constantes globales
│   └── i18n/               # Traducciones
├── supabase/               # Configuración Supabase
│   ├── migrations/         # Migraciones de BD
│   └── functions/          # Edge Functions
├── tests/                  # Tests de integración
├── .env.example           # Variables de entorno template
├── .env                   # Variables de entorno (no commitear)
└── package.json           # Dependencias y scripts
```

## 🔧 Configuración

### 1. Instalar dependencias
```bash
npm install
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
# Editar .env con tus credenciales
```

### 3. Iniciar Supabase local
```bash
npm run db:start
```

## 🚀 Scripts Disponibles

- `npm run db:start` - Inicia Supabase local
- `npm run db:stop` - Detiene Supabase local
- `npm run db:reset` - Resetea la base de datos
- `npm run functions:serve` - Sirve Edge Functions localmente
- `npm run functions:deploy` - Despliega Edge Functions
- `npm test` - Ejecuta todos los tests

## 📊 Base de Datos

### Tablas Principales:
- `profiles` - Perfiles de usuario
- `empresas` - Empresas de parking
- `zonas` - Zonas de parking
- `tarifas` - Tarifas por zona
- `tickets` - Tickets de parking
- `pagos` - Transacciones de pago
- `multas` - Multas generadas
- `tickets_historial` - Historial de tickets

### Edge Functions:
- `payment-webhook` - Webhook de Stripe
- `send-ticket-email` - Envío de tickets por email
- `send-ticket-sms` - Envío de tickets por SMS
- `send-ticket-whatsapp` - Envío de tickets por WhatsApp
- `generate-invoice-pdf` - Generación de facturas PDF
- `kiosk-sync` - Sincronización con kioscos
- `cron-daily-close` - Cierre diario automático

## 🔐 Seguridad

- Row Level Security (RLS) habilitado en todas las tablas
- Políticas de acceso por empresa y usuario
- Autenticación JWT con Supabase Auth
- Validación de permisos en Edge Functions

## 📱 Integración

Este backend se conecta con:
- **Android App** (Flutter)
- **Linux Kiosko** (Flutter Desktop)
- **Web Apps** (Next.js)
  - Web Pagos
  - Web Facturación
  - Web Inspector
  - Web Admin

## 🌐 URLs de Producción

- **Supabase Dashboard**: https://supabase.com/dashboard/project/clmretwjtgmifgfuegpc
- **API Base**: https://clmretwjtgmifgfuegpc.supabase.co
- **Edge Functions**: https://clmretwjtgmifgfuegpc.supabase.co/functions/v1/

## 📞 Soporte

Para soporte técnico, contactar a: jeffbozu