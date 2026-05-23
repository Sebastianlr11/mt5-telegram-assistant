# 📲 MT5 Telegram Assistant — Notificaciones pro de trading en tiempo real

EA para MetaTrader 5 que envía notificaciones Telegram en cada evento de trading. Apertura con SL/TP, cierre con duración y P&L neto, reporte diario automático y alerta de drawdown.

---

## ✨ Features

- 🚀 **Activación / desactivación** — Avisa cuando el EA arranca o se detiene con balance de la cuenta
- 📈 **Apertura de posición** — Par, tipo (compra/venta), ticket, volumen, precio, Stop Loss, Take Profit y hora
- 📉 **Cierre de posición** — Estado (ganancia/pérdida/breakeven), P&L neto, retorno %, swap, comisión, duración del trade, balance y equity
- 📊 **Reporte diario automático** — A la hora configurada envía: P&L del día, retorno %, operaciones ganadas/perdidas, balance, equity y drawdown actual
- 🚨 **Alerta de drawdown** — Aviso inmediato cuando el drawdown supera el umbral configurado; se resetea automáticamente al recuperar

---

## 🛠️ Stack / Tecnologías

![MQL5](https://img.shields.io/badge/MQL5-Expert_Advisor-00d9ff?style=flat-square&logo=metatrader&logoColor=white)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader_5-compatible-00d9ff?style=flat-square)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)

---

## 🚀 Instalación

1. Copia `AsistenteTelegram.mq5` a `MQL5\Experts\`
2. Compila con **F7** en MetaEditor
3. En MT5: `Herramientas → Opciones → Asesores Expertos` → activar **"Permitir solicitudes web"** y añadir `https://api.telegram.org`
4. Arrastra el EA a cualquier chart y configura los parámetros

---

## ⚙️ Configuración

| Parámetro | Descripción | Default |
|---|---|---|
| `InpToken` | Bot Token de Telegram | — |
| `InpChatID` | Chat ID donde llegan los mensajes | — |
| `InpHoraReporte` | Hora del reporte diario (hora servidor MT5) | `17` |
| `InpAlertaDD` | % de drawdown que dispara la alerta | `15.0` |

### Cómo obtener el Token y Chat ID

1. Habla con [@BotFather](https://t.me/BotFather) en Telegram → `/newbot` → copia el token
2. Envía un mensaje a tu bot y visita `https://api.telegram.org/bot<TOKEN>/getUpdates` para obtener tu `chat_id`

---

## 📐 Arquitectura

```
AsistenteTelegram.mq5
├── SendTelegram()          — envía cualquier mensaje vía WebRequest
├── OnInit()                — aviso de activación + inicia timer 30s
├── OnDeinit()              — aviso de desactivación
├── OnTimer()               — reporte diario + check drawdown cada 30s
├── OnTradeTransaction()    — captura aperturas y cierres en tiempo real
│   ├── DEAL_ENTRY_IN       — mensaje de apertura con SL/TP
│   └── DEAL_ENTRY_OUT      — mensaje de cierre con duración + P&L
├── EnviarReporteDiario()   — estadísticas del día desde el historial
├── CheckDrawdown()         — alerta si equity cae bajo el umbral
└── PosTrack*()             — registra hora de apertura para calcular duración
```

---

## 📄 Licencia

[MIT](LICENSE) — Libre para uso personal y comercial.
