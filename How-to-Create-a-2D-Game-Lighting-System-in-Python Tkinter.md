# How to Create a 2D Game Lighting System in Python Tkinter

![Thumbnail](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/01-thumbnail.png)

## Introduction

In this guide, you'll build a lighting system on a 2D tile map using Python and Tkinter. The player will be able to toggle a torch on and off to illuminate their surroundings.

The [source code](https://github.com/BriannaLadson/BL-Codes-Tutorials/tree/main/python-tkinter-2d-game-lighting-system) is freely available on GitHub.

![Torch demo](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/02-torch-demo.gif)

And you can also press Enter to randomize the light color.

![Random colors](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/03-random-colors.gif)

## Starter Code

Here's the starter code for the project.

```python
from tkinter import *

class Root(Tk):
	def __init__(self):
		super().__init__()
		self.title("Lighting System")
		self.state("zoomed")

		self.tile_map = tile_map = TileMap(self)
		tile_map.pack(fill=BOTH, expand=1)

class TileMap(Canvas):
	def __init__(self, parent):
		super().__init__(
			parent,
			highlightbackground="black",
			highlightthickness=2,
		)

		self.root = parent

		self.map_size = 11

		self.tiles = []

		self.bind("<Configure>", self.update_map)

	def update_map(self, event=None):
		self.update_idletasks()

		self.draw_tiles()

		self.draw_player()

	def draw_tiles(self):
		canvas_width = self.winfo_width()
		canvas_height = self.winfo_height()

		tile_width = canvas_width / self.map_size
		tile_height = canvas_height / self.map_size

		if not self.tiles:
			for sy in range(self.map_size):
				row = []

				for sx in range(self.map_size):
					tx = sx * tile_width
					ty = sy * tile_height

					rect = self.create_rectangle(
						tx, ty,
						tx + tile_width,
						ty + tile_height,
						tags="tile",
						fill="black",
					)

					row.append(rect)

				self.tiles.append(row)

		for sy in range(self.map_size):
			for sx in range(self.map_size):
				rect = self.tiles[sy][sx]

				tx = sx * tile_width
				ty = sy * tile_height

				self.coords(
					rect,
					tx, ty,
					tx + tile_width,
					ty + tile_height,
				)

	def draw_player(self):
		tile_width = self.winfo_width() / self.map_size
		tile_height = self.winfo_height() / self.map_size

		center = self.map_size // 2

		cx = (center + 0.5) * tile_width
		cy = (center + 0.5) * tile_height

		font_size = max(1, int(min(tile_width, tile_height) * 0.5))
		font = ("TkDefaultFont", font_size, "bold")

		if not hasattr(self, "player_item"):
			self.player_item = self.create_text(
				cx, cy,
				text="@",
				font=font,
				fill="white"
			)

		else:
			self.coords(self.player_item, cx, cy)
			self.itemconfig(self.player_item, font=font)

		self.tag_raise(self.player_item)

if __name__ == "__main__":
	root = Root()

	root.mainloop()
```

It creates a Tkinter window that contains an 11x11 black tile map with the player character centered inside.

![Starter map](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/04-starter-map.png)

## Toggling the Torch

The first step is to add the ability to toggle the torch on and off.

Inside of the `TileMap` class, we'll create a `torch_active` attribute and set it to `False` by default.

```python
self.torch_active = False
```

Then we'll add a method called `toggle_torch` that switches `torch_active` between `True` and `False` using the not operator.

```python
def toggle_torch(self, event=None):
	self.torch_active = not self.torch_active
```

For debugging purposes, we'll add a print statement to display the current value of `torch_active`.

```python
print(f"Torch Active: {self.torch_active}")
```

Inside of the `Root` class, we'll bind the method to the 't' key.

```python
self.bind("t", tile_map.toggle_torch)
```

Run the code and press 't' a few times. When you check the cmd line, you should see the following. Torch Active should be alternating between `True` and `False`.

![Torch debug](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/05-torch-debug.png)

If that's working, you can remove the print statement from `toggle_torch`.

```python
def toggle_torch(self, event=None):
	self.torch_active = not self.torch_active
```

## Illuminating the Tiles
![Torch toggle](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/06-torch-toggle.gif)

The tiles surrounding the torch should be illuminated. In this section, we'll determine which tiles should receive light and update their colors.

The light radius determines how far the light reaches from its source, measured in tiles.

We'll add a `light_radius` attribute to the `TileMap` class and set it to 4.

```python
self.light_radius = 4
```

### Square Radius
![Square radius](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/07-square-radius.png)

Next, we'll determine which tiles could potentially be lit by the torch. To do this, we'll identify all the tiles within a square radius around the player. This allows us to narrow our search without having to check every tile on the map.


We'll start by adding a new method called `get_tiles_in_square_radius` with `cx`, `cy`, and radius as the parameters.

```python
def get_tiles_in_square_radius(self, cx, cy, radius):
```

`cx` and `cy` are the X and Y coordinates for the center of the square radius, which is also the location of the player and the torch. The radius is the light radius that we specified earlier.

![Center coordinates](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/08-center-coordinates.gif)

This method will return a list of tile coordinates, so we'll start by initializing an empty list.

```python
tiles = []
```

We need to get the X, Y coordinates of all of the tiles that fall within the square radius so that we can place them inside of the list.

![Square tiles](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/09-square-tiles.gif)

To get these coordinates, we first need to determine the top-left and bottom-right corners of the square.

![Square corners](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/10-square-corners.png)

We can calculate the top-left corner by subtracting the radius from both `cx` and `cy`.

```python
min_x = cx - radius
min_y = cy - radius
```

Similarly, we can calculate the bottom-right corner by adding the radius to both `cx` and `cy`.

```python
max_x = cx + radius
max_y = cy + radius
```

Depending on the location of the light source and the size of the light radius, the square may extend beyond the boundaries of the tile map.

![Out of bounds](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/11-out-of-bounds.png)

To prevent this, we'll use the `max()` and `min()` functions to ensure that our coordinates remain within the boundaries of the tile map. The minimum valid coordinate is 0, and the maximum valid coordinate is `self.map_size - 1`.

![Map boundaries](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/12-map-boundaries.png)

We'll use the `max()` function to ensure that the X and Y coordinates of the top-left corner are never less than 0.

```python
min_x = max(0, cx - radius)
min_y = max(0, cy - radius)
```

Similarly, we'll use the `min()` function to ensure that the X and Y coordinates of the bottom-right corner never exceed the maximum coordinate of the tile map.

```python
max_x = min(self.map_size - 1, cx + radius)
max_y = min(self.map_size - 1, cy + radius)
```

Now that we have the coordinates of the top-left and bottom-right corners of the square, we can iterate through each X and Y.

```python
for sy in range(min_y, max_y + 1):
	for sx in range(min_x, max_x + 1):
```

Since the `range()` function excludes its stop value, we'll add 1 to `max_x` and `max_y` to include the coordinates of the bottom-right corner.

This is what's happening visually.

![Square iteration](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/13-square-iteration.gif)

Now we can store the X,Y coordinates in a tuple and add them to the tiles list. Then we can return the list.

```python
for sy in range(min_y, max_y + 1):
		for sx in range(min_x, max_x + 1):
			tiles.append((sx, sy))

return tiles
```

### Circle Radius

The square radius gives us a list of tiles that could be lit. The circle radius allows us to narrow that list down to tiles that fall within the light's reach.

First, we'll add a method called `get_tiles_in_circle_radius` to the `TileMap`. Again, we'll pass in the `cx`, `cy`, and radius as parameters.

```python
def get_tiles_in_circle_radius(self, cx, cy, radius):
```

This method will also be returning a list of tiles, so we'll create an empty list for it.

```python
tiles = []
```

Next, we'll call `get_tiles_in_square_radius` to get the list of tiles.

```python
square_tiles = self.get_tiles_in_square_radius(cx, cy, radius)
```

Now, we'll iterate through each pair of X and Y coordinates in `square_tiles`.

```python
for sx, sy in square_tiles:
```

To determine whether each tile in `square_tiles` is within the circle radius, we'll use the distance formula.

You can use the `dist()` function from Python's built-in math module to calculate the distance between two points.

![Distance formula](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/14-distance-formula.png)

However, for this tutorial, we'll implement the distance formula from scratch so that we can better understand how it works. Add a new method called `get_distance` to the `TileMap` class. It'll have the parameters `x1`, `y1`, `x2`, and `y2`.

```python
def get_distance(self, x1, y1, x2, y2):
```

The distance formula allows us to calculate the straight-line distance between two points. Those two points are represented with `x1`, `y1` and `x2`, `y2`.

![Distance points](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/15-distance-points.png)

The first thing we need to calculate is the difference between the X coordinates and the difference between the Y coordinates. They represent the horizontal and vertical displacement between two points.

```python
dx = x2 - x1
dy = y2 - y1
```

Next, we'll square both values, add them together, and calculate the square root of the result. Raising a number to the power of 0.5 is equivalent to calculating its square root.

```python
return (dx ** 2 + dy ** 2) ** 0.5
```

Back inside of the `get_tiles_in_circle_radius` method, we can use the `get_distance` method to calculate the distance between the center of the circle and each tile within the square radius.

```python
for sx, sy in square_tiles:
	distance = self.get_distance(cx, cy, sx, sy)
```

If the distance is less than or equal to the radius, then the tile's center is within or on the boundary of the circle. We'll add its coordinates to the tiles list.

```python
if distance <= radius:
	tiles.append((sx, sy))
```

There's a lot going on in this drawing but visually, this is what is happening.

![Circle radius](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/16-circle-radius.png)

Finally, we'll return the tiles list.

```python
for sx, sy in square_tiles:
		distance = self.get_distance(cx, cy, sx, sy)

		if distance <= radius:
			tiles.append((sx, sy))

return tiles
```

### Applying the Light

Now that we can determine which tiles fall within the circle radius, we'll add a new method called `apply_lighting` to the `TileMap` class.

```python
def apply_lighting(self):
```

We only want to illuminate the tiles when the torch is active. If the torch is inactive, we'll exit the method.

```python
if not self.torch_active:
	return
```

Next, we'll get the coordinates of the center tile, which is where the player and the torch are located.

```python
center = self.map_size // 2
```

We'll pass these coordinates and the light radius into the `get_tiles_in_circle_radius` method to get the list of tiles that we need to illuminate.

```python
tiles = self.get_tiles_in_circle_radius(center, center, self.light_radius)
```

Now we can iterate through the coordinates, retrieve the corresponding rectangle from `self.tiles`, and change its fill color to white.

```python
for sx, sy in tiles:
	rect = self.tiles[sy][sx]

	self.itemconfig(rect, fill="white")
```

### Resetting the Tile Colors

When the player turns the torch off, the illuminated tiles should return to their original black color.

Inside of the `draw_tiles` method, we'll add the following line immediately after updating each rectangle's coordinates.

```python
self.itemconfig(rect, fill="black")
```

This ensures that all of the tiles are reset to black before we apply the lighting again.

### Changing the Player's Color

Since the illuminated tiles are white, we'll change the player's color to black so that we can distinguish the player from the surrounding tiles.

Inside of the `draw_player` method, change the fill color of the text from white to black.

```python
if not hasattr(self, "player_item"):
	self.player_item = self.create_text(
		cx, cy,
		text="@",
		font=font,
		fill="black"
	)
```

This will also make the player invisible when the torch is inactive.

### Updating the Tile Map

Finally, we'll update the `update_map` method to call `apply_lighting` after drawing the tiles.

```python
def update_map(self, event=None):
	self.update_idletasks()

	self.draw_tiles()

	self.apply_lighting()

	self.draw_player()
```

We'll also update the `toggle_torch` method so that the tile map is updated whenever the player toggles the torch.

```python
def toggle_torch(self, event=None):
	self.torch_active = not self.torch_active

	self.update_map()
```

Run the code and press 't' to toggle the torch on and off.

![Uniform light](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/17-uniform-light.gif)

## Light Falloff

![Falloff preview](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/18-falloff-preview.gif)

Currently, all of the illuminated tiles receive the same amount of light, regardless of their distance from the torch. In this section, we'll make the tiles gradually become darker as their distance from the torch increases.

Light falloff describes how the strength of light decreases as the distance from its source increases.

Since the player is holding the torch, the player's tile should receive 100% of the light. Tiles at the edge of the light radius should receive 0% of the light.

The image below illustrates how the brightness of the surrounding tiles decreases as their distance from the light source increases. The percentages are simplified to illustrate this concept.

![Brightness diagram](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/19-brightness-diagram.png)

### Calculating Brightness

We'll add a new method called `get_brightness` to the `TileMap` class. It'll take distance and radius as parameters.

```python
def get_brightness(self, distance, radius):
```

We can divide the distance by the radius to get a value that represents how far the tile is from the light source as a fraction of the light radius.

```python
brightness = distance / radius
```

However, this value increases as the distance increases. We want the opposite to happen, so we'll subtract the result from 1.

```python
brightness = 1 - distance / radius
```

This gives us a brightness of 1 (100%) at the center of the light and 0 (0%) at the edge of the light radius.

This is known as linear light falloff because the brightness decreases at a constant rate as the distance increases.

If the distance exceeds the radius, the brightness will become negative. To prevent this, we'll use the `max()` function to ensure that the brightness never falls below 0.

```python
brightness = max(0, 1 - distance / radius)
```

Finally, we can return the brightness.

```python
def get_brightness(self, distance, radius):
	brightness = max(0, 1 - distance / radius)

	return brightness
```

Since we don't need to store the brightness in a variable before returning it, we can simplify the method to the following.

```python
def get_brightness(self, distance, radius):
	return max(0, 1 - distance / radius)
```

Back inside of the `apply_lighting` method, we'll calculate the distance between each tile and the light source.

```python
for sx, sy in tiles:
	rect = self.tiles[sy][sx]

	distance = self.get_distance(center, center, sx, sy)
```

Then we'll pass the distance and the light radius into the `get_brightness` method to calculate the tile's brightness.

```python
brightness = self.get_brightness(distance, self.light_radius)
```

### Adjusting the Tile Colors

Now that we can calculate the brightness of each tile, we need to use that value to adjust the tile's color.

We'll start by adding a `light_color` attribute to the `TileMap` class. We'll represent the color using RGB values and set it to white by default.

```python
self.light_color = (255, 255, 255)
```

RGB stands for red, green, and blue. Each color channel has an integer value ranging from 0 to 255.

To decrease the brightness of a color, we can multiply each of its RGB values by the brightness.

Back inside of the `apply_lighting` method, we'll multiply each color channel by the brightness that we calculated earlier.

```python
r = self.light_color[0] * brightness
g = self.light_color[1] * brightness
b = self.light_color[2] * brightness
```

Since the brightness is a floating-point number, the resulting values may contain decimals. We'll use the `int()` function to convert them into integers.

```python
r = int(self.light_color[0] * brightness)
g = int(self.light_color[1] * brightness)
b = int(self.light_color[2] * brightness)
```

Next, we'll convert the RGB values into a hexadecimal color string so that we can use it in Tkinter.

```python
color = f"#{r:02x}{g:02x}{b:02x}"
```

The `02x` format specifier converts each integer into a hexadecimal value with at least two digits, adding a leading zero if necessary.

Finally, we'll change the fill color of the rectangle from white to the color that we just calculated.

```python
self.itemconfig(rect, fill=color)
```

Run the code and turn on the torch. The tiles should now gradually become darker as their distance from the torch increases.

![Falloff result](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/20-falloff-result.gif)

## Colored Light

![Colored preview](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/21-colored-preview.gif)

Now that we're using RGB values to represent the light's color, we can easily change the color of the light without modifying the lighting algorithm.

In this section, we'll give the player the ability to randomize the light's color by pressing the Enter key.

We'll start by importing Python's built-in random module at the top of the script.

```python
import random
```

Next, we'll add a new method called `get_random_color` to the `TileMap` class.

```python
def get_random_color(self, event=None):
```

Since each RGB color channel has a value ranging from 0 to 255, we can use the `randint()` function to generate a random integer within that range for each color channel.

We'll store these values in a tuple and assign it to the `light_color` attribute.

```python
self.light_color = (
	random.randint(0, 255),
	random.randint(0, 255),
	random.randint(0, 255),
)
```

Then we'll call the `update_map` method to apply the new light color to the tiles.

```python
self.update_map()
```

Finally, inside of the `Root` class, we'll bind the `get_random_color` method to the Enter key.

```python
self.bind("<Return>", tile_map.get_random_color)
```

Run the code, turn on the torch, and press Enter a few times. The color of the light should change each time you press Enter.

![Colored result](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-2d-game-lighting-system/media/22-colored-result.gif)

## Complete Code

```python
from tkinter import *
import random

class Root(Tk):
	def __init__(self):
		super().__init__()
		self.title("Lighting System")
		self.state("zoomed")

		self.tile_map = tile_map = TileMap(self)
		tile_map.pack(fill=BOTH, expand=1)

		self.bind("t", tile_map.toggle_torch)

		self.bind("<Return>", tile_map.get_random_color)

class TileMap(Canvas):
	def __init__(self, parent):
		super().__init__(
			parent,
			highlightbackground="black",
			highlightthickness=2,
		)

		self.root = parent

		self.map_size = 11

		self.tiles = []

		self.torch_active = False

		self.light_radius = 4

		self.light_color = (255, 255, 255)

		self.bind("<Configure>", self.update_map)

	def update_map(self, event=None):
		self.update_idletasks()

		self.draw_tiles()

		self.apply_lighting()

		self.draw_player()

	def draw_tiles(self):
		canvas_width = self.winfo_width()
		canvas_height = self.winfo_height()

		tile_width = canvas_width / self.map_size
		tile_height = canvas_height / self.map_size

		if not self.tiles:
			for sy in range(self.map_size):
				row = []

				for sx in range(self.map_size):
					tx = sx * tile_width
					ty = sy * tile_height

					rect = self.create_rectangle(
						tx, ty,
						tx + tile_width,
						ty + tile_height,
						tags="tile",
						fill="black",
					)

					row.append(rect)

				self.tiles.append(row)

		for sy in range(self.map_size):
			for sx in range(self.map_size):
				rect = self.tiles[sy][sx]

				tx = sx * tile_width
				ty = sy * tile_height

				self.coords(
					rect,
					tx, ty,
					tx + tile_width,
					ty + tile_height,
				)

				self.itemconfig(rect, fill="black")

	def draw_player(self):
		tile_width = self.winfo_width() / self.map_size
		tile_height = self.winfo_height() / self.map_size

		center = self.map_size // 2

		cx = (center + 0.5) * tile_width
		cy = (center + 0.5) * tile_height

		font_size = max(1, int(min(tile_width, tile_height) * 0.5))
		font = ("TkDefaultFont", font_size, "bold")

		if not hasattr(self, "player_item"):
			self.player_item = self.create_text(
				cx, cy,
				text="@",
				font=font,
				fill="black"
			)

		else:
			self.coords(self.player_item, cx, cy)
			self.itemconfig(self.player_item, font=font)

		self.tag_raise(self.player_item)

	def toggle_torch(self, event=None):
		self.torch_active = not self.torch_active

		self.update_map()

	def get_tiles_in_square_radius(self, cx, cy, radius):
		tiles = []

		min_x = max(0, cx - radius)
		min_y = max(0, cy - radius)

		max_x = min(self.map_size - 1, cx + radius)
		max_y = min(self.map_size - 1, cy + radius)

		for sy in range(min_y, max_y + 1):
			for sx in range(min_x, max_x + 1):
				tiles.append((sx, sy))

		return tiles

	def get_distance(self, x1, y1, x2, y2):
		dx = x2 - x1
		dy = y2 - y1

		return (dx ** 2 + dy ** 2) ** 0.5

	def get_tiles_in_circle_radius(self, cx, cy, radius):
		tiles = []

		square_tiles = self.get_tiles_in_square_radius(cx, cy, radius)

		for sx, sy in square_tiles:
			distance = self.get_distance(cx, cy, sx, sy)

			if distance <= radius:
				tiles.append((sx, sy))

		return tiles

	def apply_lighting(self):
		if not self.torch_active:
			return

		center = self.map_size // 2

		tiles = self.get_tiles_in_circle_radius(center, center, self.light_radius)

		for sx, sy in tiles:
			rect = self.tiles[sy][sx]

			distance = self.get_distance(center, center, sx, sy)

			brightness = self.get_brightness(distance, self.light_radius)

			r = int(self.light_color[0] * brightness)
			g = int(self.light_color[1] * brightness)
			b = int(self.light_color[2] * brightness)

			color = f"#{r:02x}{g:02x}{b:02x}"

			self.itemconfig(rect, fill=color)

	def get_brightness(self, distance, radius):
		return max(0, 1 - distance / radius)

	def get_random_color(self, event=None):
		self.light_color = (
			random.randint(0, 255),
			random.randint(0, 255),
			random.randint(0, 255),
		)

		self.update_map()

if __name__ == "__main__":
	root = Root()

	root.mainloop()
```

## Conclusion

In this guide, we created a 2D lighting system using Python and Tkinter. We covered three fundamental concepts:

- Using the distance formula to determine which tiles receive light.

- Implementing linear light falloff to calculate brightness.

- Manipulating RGB values to create colored lighting.

These concepts can be used to build more advanced lighting systems for 2D games.

## Links

- [Coding Videos](https://youtube.com/@blcodes1) - Watch videos exploring Python/Tkinter game development.
