# SPI Base Frontend

> Frontend base del Sistema de Pagos Inmediatos (SPI) colombiano.

| Campo | Detalle |
|---|---|
| **Repositorio** | [spi-base-front-end](https://github.com/karpay-praxis/spi-base-front-end) |
| **CONTEXT.md** | ❌ Pendiente crear |
| **Tech** | Angular 16, Ionic, Capacitor, Android, Docker |
| **Rama principal** | `main` |
| **Puerto** | 4200 |
| **Estado** | 🔄 En desarrollo — CONTEXT.md pendiente |

---

## Descripcion

Frontend base del Sistema de Pagos Inmediatos colombiano. Proyecto Angular 16 con
Ionic y Capacitor que permite compilar tanto una aplicacion web como una app Android
nativa. Incluye soporte para internacionalizacion (i18n) en español e ingles.

---

## Tecnologias

| Tecnologia | Version | Proposito |
|---|---|---|
| Angular | 16 | Framework principal |
| Ionic | 5.x | Componentes UI mobile-first |
| Capacitor | 5.x | Bridge nativo para Android |
| Android (Gradle) | — | App nativa Android |
| Docker + Nginx | — | Despliegue web |
| SonarQube | — | Analisis de calidad |

---

## Estructura

spi-base-front-end/
├── src/
│ ├── app/
│ │ ├── core/ # Guards, interceptors, servicios core
│ │ ├── home/ # Pagina principal
│ │ ├── login/ # Autenticacion
│ │ ├── shared/ # Componentes compartidos
│ │ └── welcome/ # Pantalla de bienvenida
│ ├── assets/
│ │ ├── i18n/ # Traducciones ES/EN
│ │ ├── images/ # Imagenes y logos
│ │ └── icons/ # Iconos SVG
│ └── environments/ # Configuracion por ambiente
├── android/ # Proyecto Android nativo (Capacitor)
├── docker-compose.yml # Despliegue web
└── Dockerfile # Imagen Docker con Nginx


---

## Funcionalidades

| Funcionalidad | Estado |
|---|---|
| Estructura base Angular 16 + Ionic | ✅ Implementado |
| Internacionalizacion ES/EN (i18n) | ✅ Implementado |
| App Android nativa via Capacitor | ✅ Implementado |
| Pantalla de login | ✅ Implementado |
| Despliegue Docker + Nginx | ✅ Implementado |
| Analisis SonarQube configurado | ✅ Implementado |
| Integracion con APIs del ecosistema | 🔄 Pendiente |

---

## Levantar el Servicio

```bash
# Web
npm install
ng serve
# http://localhost:4200

# Docker
docker-compose up --build

# Android (requiere Android Studio)
npx cap sync android
npx cap open android
```

---

## Alertas

> ❌ **CONTEXT.md no existe** — pendiente critico. Crear antes de
> agregar a la documentacion oficial del ecosistema.

---

## Pendientes

- [ ] Crear CONTEXT.md — **CRITICO**
- [ ] Documentar integracion con APIs del ecosistema
- [ ] Definir flujos de pantallas del SPI
- [ ] Configurar variables de entorno por ambiente

---

*[[Home]] | [[Karpay-SPI-Web]] | [[Karpay-GT-Colombia-Profile]]*