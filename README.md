# CSS Grid Parking Garage

This exercise uses CSS Grid to park five vehicles on a 3 × 3 grid while keeping the middle lane clear.

![CSS Grid Parkeringshus](./resultat.png)

## Run locally

Open [övning2.html](./övning2.html) in a browser. Keep [garage-grid.css](./garage-grid.css) in the same folder. No installation is required.

## How the layout works

The garage has three equal columns and three rows, each 120 pixels tall. The roadway occupies column 2 from grid line 1 to line 4, so it runs the full height of the garage.

Four vehicles each occupy one spot. The limousine starts in the second row of the right column and spans the two remaining rows.

```css
.vip-limo {
    grid-column: 3;
    grid-row: 2 / span 2;
}
```

## Narrow screens

The garage keeps all three columns as the window narrows. At 520 pixels and below, the title, lane label and vehicle icons scale with the viewport width.

![Parking garage at 375 pixels wide with the center lane clear](./responsive.png)
