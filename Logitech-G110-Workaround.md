Up until Logitech Gaming Software 8.58.177, the Logitech G110 has a bug that sometimes prevents the correct color to be shown. When the red and blue value exceed a combined total of 255 (or 271 to be precise), an overflow will happen in the intensity value. This causes the intensity to loop back to 0 and start over again.

If you use 8.58.177 or lower, you have to enable a workaround that temporarily fixes this limitation.

In `Devices`, `Logitech`, change `G110WorkaroundEnabled` to `true`. Check [[Configuration]] for more information on how to do this.

**Keep in mind,** that when you update your Logitech Gaming Software to a newer version, you have to change this value back to `false`, otherwise the G110 might show wrong colors.