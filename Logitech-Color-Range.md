Since Logitech Gaming Software 8.58.177, Logitech has changed their SDK a bit. Instead of having a color range from 0 - 255 for each color, it's now measured in percentages (0 - 100).

If you use an older version than 8.58.177 (it's still easier to just update), you have to change a setting in order to get full brightness on your Logitech devices.

In `Devices`, `Logitech`, `ColorRange`, change `LogitechMax` to `255`. Check [[Configuration]] for more information on how to do this.

**Keep in mind,** that when you update your Logitech Gaming Software, you have to change this value back to `100`, otherwise it doesn't work properly anymore.