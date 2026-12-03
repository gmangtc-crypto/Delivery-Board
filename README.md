# Delivery Board

A weekly delivery board, Monday to Friday, with **Time sensitive** and **Anytime** columns.

- Each delivery has an order #, customer, town, run (1st/2nd/…), deliver-by time, notes, drivers, and a Delivered checkbox
- Day notes (Incoming / Person out / Note)
- Drag tiles to move them, with Undo after moves and deletes
- Two-week view, a calendar to jump to past weeks, and a filter by driver
- TV mode (`#tv`) for a wall screen and a driver view (`#driver`) for phones

The whole app is a single file, `index.html`.

## Saving

Shared saving uses the Claude artifact database. That only works when the page is opened as a Claude artifact.
Opened anywhere else (for example GitHub Pages or straight from disk), the page saves to that browser only.
