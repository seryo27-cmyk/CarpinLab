<p align="center"><img src="assets/banner.png" alt="CarpinLab" width="460"></p>

# CarpinLab

**Diseñador 3D de muebles de madera, en el navegador.** Cargás tus propias medidas, ves el mueble en 3D, comprobás que se pueda fabricar y obtenés el despiece, el plan de corte, la lista de compras y los planos.

![CarpinLab](docs/captura.jpg)

## Qué hace

- **Plantillas** (mesa, banco, biblioteca, escritorio, baúl, mesas redondas y torneadas…) o diseño desde cero.
- **Plano 2D + visor 3D** sincronizados: Frente, Planta y Lateral, con reglas, guías, imanes y cotas.
- **Formas:** rectángulo, círculo, arcos, bóveda, banda curva, torneado; **calar, fresar y dividir** piezas.
- **Herrajes:** correderas, bisagras de taza (3 tipos: recta, semicurva y curva, con pivote dinámico de 0° a 110° y aviso de colisión de puertas), ruedas y tiradores; armado rápido de cajones y puertas.
- **Mecanismos:** abrí puertas y cajones en 3D para probarlos antes de fabricar.
- **Ensambles y control:** detecta uniones, piezas que se pisan, pandeo de estantes y peso estimado.
- **Despiece, plan de corte en placas y lista de compras.**
- **Exporta** plano, documento de piezas, compras, CSV y modelo 3D (STL, en mm). Guarda y abre proyectos (`.json`).
- Manual de uso integrado (botón **📖 Manual de uso**) y en [`docs/manual.html`](docs/manual.html).

## Cómo usarlo

No requiere instalación ni servidor ni conexión a internet.

1. Descargá o cloná el repositorio.
2. Abrí `index.html` con un navegador moderno (Chrome, Edge, Firefox o Safari).

Para publicarlo en línea, activá **GitHub Pages** sobre la rama principal (el archivo `.nojekyll` ya está incluido).

Tus proyectos se guardan automáticamente en el navegador (`localStorage`). Para llevarlos a otro equipo usá **Guardar proyecto** y **Abrir proyecto**.

## Estructura

```
index.html        La aplicación completa (un solo archivo)
vendor/           Three.js r128 (MIT), copia local para uso sin conexión
docs/             Manual de uso y captura
assets/           Logo e ícono
```

## Contribuir

Los reportes de errores, ideas y mejoras son bienvenidos: leé [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licencia

El código se distribuye bajo la licencia **Apache‑2.0** (ver [`LICENSE`](LICENSE) y [`NOTICE`](NOTICE)).
Las bibliotecas de terceros se listan en [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
El nombre y el logo de CarpinLab tienen un tratamiento aparte: ver [`BRANDING.md`](BRANDING.md).

> Los resultados (resistencia de estantes, pesos, colisiones) son estimaciones de ayuda al diseño y no reemplazan el cálculo estructural ni la prueba con los herrajes reales.
