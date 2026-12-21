<div align="center">

# 📒 Papelería Nobleza · Punto de venta

**Sistema de punto de venta hecho a la medida para una papelería real en Tepic, Nayarit.**
Funciona sin internet en la computadora de la tienda y se puede consultar desde el celular por la red local.

### [▶ Abrir la demo](https://TU-USUARIO.github.io/papeleria-demo/)

*La demo corre completa en el navegador, también en iPhone y Android. No necesita servidor ni cuenta.*

![Gráficas](capturas/graficas.png)

</div>

---

## ¿Qué es?

Es el sistema con el que se cobra, se lleva el catálogo y se revisan las ventas de una papelería de barrio.
Nació de una necesidad concreta: cobrar rápido en mostrador, con cientos de artículos parecidos entre sí
(hojas, folders, plumas, cintas en varios tamaños), sin depender de internet ni de una suscripción mensual.

> **Sobre esta demo:** es la misma interfaz del sistema real, con la lógica del servidor reescrita en JavaScript
> para que corra sola en el navegador. El catálogo es una muestra con **precios ficticios** y las ventas son
> **inventadas**; se regeneran cada día. Lo que captures se guarda solo en tu dispositivo.

## Funciones principales

| | |
|---|---|
| 🔎 **Búsqueda tolerante** | Encuentra el artículo aunque se escriba con faltas, en plural o con un alias («contac», «resistol»). Los artículos esenciales aparecen primero. |
| 📝 **Venta dictada como lista** | `2 hojas carta, pluma bic y borrador` arma la venta completa; `imp 48` cobra por monto en vez de cantidad. |
| ✂️ **Medias unidades** | Medio metro de contact o de listón se redondea al peso siguiente, como se cobra en la tienda. |
| 💾 **Ventas guardadas** | Una venta se puede dejar pendiente con nombre y retomarla después. |
| 🧾 **Ticket y cotización** | Se generan como imagen para mandarlos por WhatsApp. |
| 📊 **Reporte** | Totales por periodo, categoría y forma de pago, con exportación a Excel. |
| 📈 **Gráficas interactivas** | Ventas por hora, semana y mes; mapa de calor de horas pico; lo más vendido por dinero o por piezas. |
| 👁️ **Modo discreto** | Oculta los montos en pantalla con un clic, útil frente a clientes. |
| 🌙 **Modo oscuro** | Y diseño adaptado al celular. |
| 🔐 **Acceso desde el celular** | Por la red local de la tienda, protegido con PIN. |
| 🗄️ **Respaldos** | Copia diaria automática y respaldo a USB. |

## Capturas

<table>
<tr>
<td width="50%"><img src="capturas/venta.png" alt="Venta dictada como lista"><br><sub>Venta dictada como lista</sub></td>
<td width="50%"><img src="capturas/reporte.png" alt="Reporte"><br><sub>Reporte del periodo</sub></td>
</tr>
<tr>
<td><img src="capturas/articulos.png" alt="Catálogo"><br><sub>Catálogo con buscador</sub></td>
<td><img src="capturas/oscuro.png" alt="Modo oscuro"><br><sub>Modo oscuro</sub></td>
</tr>
</table>

<p align="center"><img src="capturas/celular.png" alt="Vista en celular" width="300"><br><sub>Vista en celular</sub></p>

## Tecnologías

**Sistema real**

- **Python 3 + Flask**: API REST con las reglas del negocio.
- **SQLite**: base de datos en un solo archivo, junto al programa.
- **Waitress**: servidor que atiende a la computadora y a los celulares de la red local.
- **HTML, CSS y JavaScript sin frameworks**: una sola página, sin dependencias externas, para que funcione sin internet.
- **openpyxl**: importación y exportación del catálogo y reportes en Excel.
- **PyInstaller**: empaquetado en un `.exe` que arranca con Windows.

**Esta demo**

- La misma página, con un módulo que intercepta las llamadas a la API y las resuelve en el navegador con `localStorage`.
- Un solo archivo `index.html`, publicado con GitHub Pages.

## Decisiones de diseño

- **Sin internet a propósito.** La tienda no puede dejar de cobrar porque se cayó la conexión, y los datos del negocio se quedan en el negocio.
- **Rapidez en mostrador antes que formularios.** Todo se puede hacer escribiendo; el ratón es opcional.
- **Los reportes cuadran al centavo.** El descuento de una venta se reparte entre sus artículos, así los totales por categoría suman lo mismo que las ventas.
- **Hecho para quien lo usa.** Cada función salió de una situación real del día a día de la papelería.

## Probar la demo

1. Abre el [enlace de la demo](https://TU-USUARIO.github.io/papeleria-demo/).
2. En el celular puedes agregarla a la pantalla de inicio: en Safari, **Compartir → Añadir a pantalla de inicio**.
3. Para volver a empezar con los datos de ejemplo, agrega `#reiniciar` al final de la dirección.

Exportar a Excel, respaldos, USB y PIN no están disponibles en la demo porque dependen de la computadora de la tienda.

---

<div align="center"><sub>Desarrollado por <a href="https://github.com/TU-USUARIO">TU NOMBRE</a></sub></div>
