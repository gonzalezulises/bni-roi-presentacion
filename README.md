# Presentacion Semanal BNI - Simulador ROI

Herramienta interactiva de presentacion para miembros de BNI (Business Network International) que calcula y visualiza el Retorno de Inversion usando el **Modelo ROI Relacional Compuesto**.

[**Ver Demo en Vivo**]([https://bni-roi-simulator.vercel.app/])

---

## Que es esto?

Una presentacion web completa diseñada para explicar el valor de pertenecer a BNI, incluyendo:

- **Simulador interactivo** que calcula ROI personalizado basado en datos reales del miembro
- **Visualizaciones graficas** del retorno de inversion y composicion de valor
- **Modelo matematico** transparente que explica como se genera valor en networking
- **Animacion de sistemas** que ilustra como fluye el conocimiento hacia resultados

---

## Pestanas de la Presentacion

| Pestana | Contenido |
|---------|-----------|
| **Rizoma** | Introduccion animada sobre rediseño de sistemas organizacionales |
| **Slide** | Portada de la presentacion semanal |
| **Ejemplo** | Caso practico con datos reales de un miembro |
| **Presentacion** | Indice navegable de todas las secciones |
| **Calculadora** | Wizard de 4 pasos para calcular ROI personalizado |
| **Graficos** | Visualizacion de resultados con Chart.js |
| **Conclusiones** | Resumen y llamado a la accion |
| **Modelo** | Explicacion tecnica de la formula ROI |

---

## Modelo ROI Relacional Compuesto

El simulador utiliza una formula que captura el valor total de participar en BNI:

```
ROI = (Vr + Vp + Vn - C) / C x 100%
```

### Componentes del Valor

| Variable | Nombre | Descripcion |
|----------|--------|-------------|
| **Vr** | Valor Realizado | Ingresos de referencias que ya cerraste |
| **Vp** | Valor Pipeline | Potencial de referencias abiertas (ajustado por probabilidad) |
| **Vn** | Valor de Red | Valor intangible: conexiones, reputacion, oportunidades futuras |
| **C** | Costo Total | Membresia + cuotas mensuales + costo de oportunidad del tiempo |

### Factores de Ajuste

El modelo considera multiples factores que afectan los resultados:

- **Madurez del miembro**: Nuevos vs experimentados (curva de aprendizaje de 6-18 meses)
- **Participacion**: Asistencia a reuniones y one-to-ones
- **Nivel de atencion**: Engagement durante las reuniones
- **Calidad de referencias**: Distribucion por temperatura (frias a calientes)
- **Tamaño del capitulo**: Efecto red (Metcalfe ajustado)

---

## Caracteristicas Tecnicas

- **100% Client-Side**: Funciona sin servidor, todo en el navegador
- **Persistencia Local**: Datos guardados en localStorage
- **Responsive**: Adaptado para movil, tablet y desktop
- **Offline-Ready**: Funciona sin conexion a internet
- **Sin Dependencias de Build**: HTML + CSS + JS puro

---

## Tecnologias

| Tecnologia | Uso |
|------------|-----|
| HTML5 | Estructura |
| Tailwind CSS | Estilos (via CDN) |
| Chart.js | Graficos interactivos |
| JavaScript ES6+ | Logica y animaciones |
| SVG | Animacion de sistemas |

---

## Uso Local

1. Clona el repositorio:
```bash
git clone https://github.com/gonzalezulises/bni-roi-presentacion.git
```

2. Abre `index.html` en tu navegador

No requiere instalacion, servidor, ni build process.

---

## Estructura del Proyecto

```
bni-roi-presentacion/
├── index.html          # Aplicacion completa (HTML + CSS + JS)
├── images/
│   └── logo-rizoma.png # Logo de Rizoma
└── README.md           # Documentacion
```

---

## Deploy

El proyecto esta configurado para deploy automatico en Vercel. Cada push a `main` genera un nuevo deploy.

Para hacer tu propio deploy:

1. Fork este repositorio
2. Conecta tu fork a [Vercel](https://vercel.com)
3. Deploy automatico en cada push

---

## Personalizacion

### Cambiar datos del capitulo

Edita las constantes en `index.html`:

```javascript
const CONFIG = {
    membershipOptions: {
        '1year':  { cost: 1050, months: 12 },
        '2years': { cost: 1500, months: 24 },
        '5years': { cost: 3550, months: 60 }
    },
    monthlyFee: 30,
    // ... mas configuracion
};
```

### Cambiar branding

Busca y reemplaza:
- "Capitulo Lovebrand" por el nombre de tu capitulo
- Logo en `images/`
- Colores en las clases de Tailwind

---

## Creditos

Desarrollado por [Ulises Gonzalez](https://github.com/gonzalezulises)

Miembro de **BNI Capitulo Lovebrand**

Powered by [Rizo.ma](https://www.rizo.ma) - Rediseño de sistemas organizacionales

---

## Licencia

MIT License - Libre para usar, modificar y distribuir.
