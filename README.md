# Vuelos BCN–Vietnam julio 2027

Panel público con los vuelos de ida y vuelta más baratos de Barcelona (BCN) a
Vietnam para julio de 2027: Hanói (HAN), Ho Chi Minh (SGN), Da Nang (DAD) y
open-jaw. 1 adulto, clase turista, precios en EUR.

- **Mínimo viable:** 693 € — China Eastern, BCN–HAN–BCN, 29 jun–20 jul 2027
  (también 30 jun–21 jul), 1 escala en Shanghái.
- **Precio más bajo absoluto:** 681 € a Ho Chi Minh, con escalas de ~17 h
  (excepción por ahorro).
- **Objetivo:** alrededor de 400–500 € (no alcanzado por ahora).

La página (`index.html`) es estática y se regenera con cada comprobación de
precios (6 veces al día). Los datos vienen del histórico de vuelos; no se
inventan precios: donde la fuente no daba un dato (por ejemplo, la duración
de una escala), la celda queda vacía.

## Actualizar los datos

1. Exportar la página actualizada como `index.html` (mismo diseño, datos
   nuevos).
2. Sustituir `index.html` en la rama `main`.
3. GitHub Pages vuelve a publicar sola; la URL no cambia.

## Enlaces

- Kayak, Google Flights, Skyscanner y Agoda (leads por confirmar en vivo).
- Se descartan opciones con 3+ escalas o escalas de más de 8 h, salvo que
  ahorren más de 150 € frente a la siguiente opción viable.
