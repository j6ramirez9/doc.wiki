# SPI Web

> Aplicacion web del Sistema de Pagos Inmediatos (SPI) colombiano servida con Nginx.

| Campo | Detalle |
|---|---|
| **Repositorio** | [spi-web](https://github.com/karpay-praxis/spi-web) |
| **CONTEXT.md** | [Ver documentacion completa](https://github.com/karpay-praxis/spi-web/blob/main/CONTEXT.md) |
| **Tech** | Nginx Alpine, Docker |
| **Rama principal** | `main` |
| **Puerto** | 80 |
| **Estado** | 🔄 En desarrollo — proyecto nuevo |

---

## Descripcion

Aplicacion web para el Sistema de Pagos Inmediatos (SPI) colombiano. Sirve contenido
estatico mediante Nginx Alpine en un contenedor Docker. Proyecto nuevo con 2 commits
— estructura base configurada con Docker.

---

## Que es el SPI

El **SPI (Sistema de Pagos Inmediatos)** es la infraestructura de pagos en tiempo real
de Colombia, operada por ACH Colombia. Permite transferencias inmediatas 24/7 entre
instituciones financieras participantes con confirmacion en segundos.

---

## Funcionalidades

| Funcionalidad | Estado |
|---|---|
| Servidor web Nginx Alpine | ✅ Implementado |
| Despliegue Docker | ✅ Implementado |
| Interfaz web del SPI | 🔄 En desarrollo |
| Soporte multi-rama (main + stg) | ✅ Implementado |

---

## Estructura

spi-web/
├── CODE/ # Contenido web (HTML/CSS/JS)
├── docker-compose.yml # Expone puerto 80
├── Dockerfile # Nginx Alpine
└── README_DOCKER.md # Instrucciones Docker


---

## Levantar el Servicio

```bash
git clone https://github.com/karpay-praxis/spi-web.git
cd spi-web
docker-compose up --build

# Acceder en:
http://localhost:80
```

---

## Pendientes

- [ ] Documentar el contenido de la carpeta CODE/
- [ ] Definir framework o tecnologia del frontend
- [ ] Configurar HTTPS/SSL
- [ ] Configurar variables de entorno por ambiente

---

*[[Home]] | [[Karpay-GT-Colombia-Indirectos]] | [[Karpay-SPI-Base-Frontend]]*