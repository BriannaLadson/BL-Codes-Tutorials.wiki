![2D Game Movement](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/thumbnail.png)

## Introduction

In this guide, we'll build a 2D tile-based movement system using Python and Tkinter that works on Android through Pydroid 3.

![Android movement and zoom demonstration](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/android-demo.gif)

We'll be able to move the player in all 8 directions and zoom in and out using on-screen controls.

## Starter Code

We'll be using the code from our previous tutorial, [How to Build a Zoomable 2D Tile Map in Python Tkinter](https://medium.com/@codequest4/how-to-build-a-zoomable-2d-tile-map-in-python-tkinter-9f49d19fe8b6), as a starting point for this project.

[View starter_code.py](https://github.com/BriannaLadson/BL-Codes-Tutorials/blob/main/python-tkinter-android-tile-based-movement/starter_code.py)

```python
from tkinter import *
import random

class Root(Tk):
	def __init__(self):
		super().__init__()
		self.state("zoomed")
		
		self.min_tiles = 11
		self.max_tiles = 51
		self.map_size = 11
		
		self.tiles = []
		self.map = []
		
		self.player_x = self.max_tiles // 2
		self.player_y = self.max_tiles // 2
		
		self.canvas = Canvas(
			self,
			highlightbackground="black",
			highlightthickness=2
		)
		self.canvas.pack(fill=BOTH, expand=1)
		
		self.generate_map()
		
		self.bind("<+>", self.zoom_in)
		self.bind("<minus>", self.zoom_out)
		
		self.bind("<Left>", self.move_left)
		self.bind("<Right>", self.move_right)
		self.bind("<Up>", self.move_up)
		self.bind("<Down>", self.move_down)
		
		self.bind("<Configure>", self.update_map)
		
	def generate_map(self):
		water_patches_num = 15
		
		blue_patches = []
		
		for _ in range(water_patches_num):
			w = random.randint(3, 7)
			h = random.randint(3, 7)
			
			x = random.randint(0, self.max_tiles - w)
			y = random.randint(0, self.max_tiles - h)
			
			blue_patches.append((x, x + w, y, y + h))
			
		for y in range(self.max_tiles):
			for x in range(self.max_tiles):
				tile_color = "green"
				
				for x0, x1, y0, y1 in blue_patches:
					if x0 <= x < x1 and y0 <= y < y1:
						tile_color = "blue"
						break
						
				self.map.append(tile_color)
				
	def update_map(self, event=None):
		self.canvas.update_idletasks()
		
		self.draw_tiles()
		self.draw_player()
		
	def draw_tiles(self):
		canvas_width = self.canvas.winfo_width()
		canvas_height = self.canvas.winfo_height()
		
		tile_width = canvas_width / self.map_size
		tile_height = canvas_height / self.map_size
		
		if not self.tiles:
			self.canvas.delete("tile")
			
			for sy in range(self.map_size):
				row = []
				
				for sx in range(self.map_size):
					tx = sx * tile_width
					ty = sy * tile_height
					
					rect = self.canvas.create_rectangle(
						tx, ty,
						tx + tile_width, ty + tile_height,
						tags="tile",
					)
					
					row.append(rect)
					
				self.tiles.append(row)
				
		half = self.map_size // 2
		
		for sy in range(self.map_size):
			for sx in range(self.map_size):
				wx = self.player_x - half + sx
				wy = self.player_y - half + sy
				
				if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
					idx = wy * self.max_tiles + wx
					color = self.map[idx]
				else:
					color = "black"
					
				tx = sx * tile_width
				ty = sy * tile_height
				
				rect = self.tiles[sy][sx]
				
				self.canvas.coords(
					rect,
					tx, ty,
					tx + tile_width, ty + tile_height
				)
				
				self.canvas.itemconfig(rect, fill=color)
				
	def draw_player(self):
		tile_width = self.canvas.winfo_width() / self.map_size
		tile_height = self.canvas.winfo_height() / self.map_size
		
		player_scale = .5
		
		size = min(tile_width, tile_height) * player_scale
		r = size / 2
		
		center = self.map_size // 2
		
		cx = (center + .5) * tile_width
		cy = (center + .5) * tile_height
		
		if not hasattr(self, "player_item"):
			self.player_item = self.canvas.create_oval(
				cx - r, cy - r,
				cx + r, cy + r,
				fill="red"
			)
		else:
			self.canvas.coords(
				self.player_item,
				cx - r, cy - r,
				cx + r, cy + r
			)
			
		self.canvas.tag_raise(self.player_item)
		
	def zoom_in(self, event=None):
		self.map_size -= 2
		
		if self.map_size < self.min_tiles:
			self.map_size = self.min_tiles
			
		self.tiles = []
		self.update_map()
		
	def zoom_out(self, event=None):
		self.map_size += 2
		
		if self.map_size > self.max_tiles:
			self.map_size = self.max_tiles
			
		self.tiles = []
		self.update_map()
		
	def move_left(self, event=None):
		if self.player_x > 0:
			self.player_x -= 1
			
			self.update_map()
			
	def move_right(self, event=None):
		if self.player_x < self.max_tiles - 1:
			self.player_x += 1
			
			self.update_map()
			
	def move_up(self, event=None):
		if self.player_y > 0:
			self.player_y -= 1
			
			self.update_map()
			
	def move_down(self, event=None):
		if self.player_y < self.max_tiles - 1:
			self.player_y += 1
			
			self.update_map()
			
			
if __name__ == "__main__":
	root = Root()
	root.mainloop()
```

If you run the code on your computer, you'll be able to move in 4 directions using the arrow keys and zoom in and out using the plus and minus keys.

![Desktop starter map](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/desktop-starter.gif)

The underlying map and movement logic is the same whether we're developing for desktop or mobile. The main difference is how the player interacts with the game.

Instead of relying on a physical keyboard, we'll need to create a touch interface.

## Getting It Running on Android

The first step is to get our existing code running on Android.

If you try to run the starter code in Pydroid 3 as is, you'll encounter an error because of the following line inside of the Root's __init__ method.

```python
self.state("zoomed")
```

The "zoomed" window state isn't supported in this environment, so we'll simply remove this line.

If you run the code again, the map should render correctly, but we won't have any on-screen controls yet.

![Map running on Android without controls](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/android-starter.png)

## Adding the Movement Compass

Now that we have the project running in Pydroid 3, the rest of this tutorial will focus on adding a movement compass.

The movement compass is the area beneath the tile map that contains our movement and zoom controls.

![Map and movement compass layout](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/movement-compass.png)

### Adding Diagonal Movement

The next issue is that starter code only has movement logic for the cardinal directions.

![Cardinal directions](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/cardinal.png)

The logic is inside of move methods that are attached to the Root class.

```python
def move_left(self, event=None):
	if self.player_x > 0:
		self.player_x -= 1
		
		self.update_map()

def move_right(self, event=None):
	if self.player_x < self.max_tiles - 1:
		self.player_x += 1
		
		self.update_map()

def move_up(self, event=None):
	if self.player_y > 0:
		self.player_y -= 1
		
		self.update_map()

def move_down(self, event=None):
	if self.player_y < self.max_tiles - 1:
		self.player_y += 1
		
		self.update_map()
```

So we need to add the logic for the intercardinal directions.

![Intercardinal directions](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/intercardinal.png)

This is the move_northwest method.

```python
def move_northwest(self, event=None):
	if self.player_x > 0 and self.player_y > 0:
		self.player_x -= 1
		self.player_y -= 1
		
		self.update_map()
```

move_northeast

```python
def move_northeast(self, event=None):
	if self.player_x < self.max_tiles - 1 and self.player_y > 0:
		self.player_x += 1
		self.player_y -= 1
		
		self.update_map()
```

move_southwest

```python
def move_southwest(self, event=None):
	if self.player_x > 0 and self.player_y < self.max_tiles - 1:
		self.player_x -= 1
		self.player_y += 1
		
		self.update_map()
```

And finally, move_southeast.

```python
def move_southeast(self, event=None):
	if self.player_x < self.max_tiles - 1 and self.player_y < self.max_tiles - 1:
		self.player_x += 1
		self.player_y += 1
		
		self.update_map()
```

### Creating the UI

Now that we have all of the necessary movement logic, we can create the UI.

We'll create a MovementCompass class that inherits from Tkinter's Frame class and takes a parent parameter.

```python
class MovementCompass(Frame):
	def __init__(self, parent):
		super().__init__(parent)
```

Inside of the MovementCompass, we'll start building a directions dictionary where each direction will serve as a key.

```python
directions = {
	"NW": None,
	"N": None,
	"NE": None,
	"W": None,
	"E": None,
	"SW": None,
	"S": None,
	"SE": None,
}
```

We're also going to add the (+) and (-). The keys are going to be the text for the buttons.

```python
directions = {
	"NW": None,
	"N": None,
	"NE": None,
	"W": None,
	"E": None,
	"SW": None,
	"S": None,
	"SE": None,
	"+": None,
	"-": None,
}
```

We'll be using Tkinter's grid geometry manager, which allows us to position each button within a specific row and column.

![Grid row and column indices](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/compass-grid.webp)

Each key is going to have a tuple as a value. Inside the tuple we'll define which row and column it'll go in.

```python
directions = {
	"NW": (0, 0,),
	"N": (0, 1,),
	"NE": (0, 2,),
	"W": (1, 0,),
	"E": (1, 2,),
	"SW": (2, 0,),
	"S": (2, 1,),
	"SE": (2, 2,),
	"+": (0, 3,),
	"-": (1, 3,),
}
```

The last thing we need to add to each tuple is a reference to the method that the button will call when tapped.

```python
directions = {
	"NW": (0, 0, parent.move_northwest),
	"N":  (0, 1, parent.move_up),
	"NE": (0, 2, parent.move_northeast),
	"W":  (1, 0, parent.move_left),
	"E":  (1, 2, parent.move_right),
	"SW": (2, 0, parent.move_southwest),
	"S":  (2, 1, parent.move_down),
	"SE": (2, 2, parent.move_southeast),
	"+":  (0, 3, parent.zoom_in),
	"-":  (1, 3, parent.zoom_out),
}
```

Next, we'll iterate through the directions dictionary.

```python
for direction, (row, column, command) in directions.items():
```

Then we'll use the data that we're iterating through to create the buttons.

```python
button = Button(
	self,
	text=direction,
	command=command,
	)
```

As of right now, we have to tap a button every time we want its command to execute. This can get tedious on mobile, but Tkinter provides two options that allow us to tap and hold a button instead.

The repeatdelay option determines how long the button must be held down before its command begins executing repeatedly. We'll set it to 300 milliseconds.

```python
repeatdelay=300,
```

The repeatinterval option determines how much time passes between subsequent executions of the command. We'll set it to 100 milliseconds.

```python
repeatinterval=100,
```

Next, we'll display each button by passing its row and column values into the grid() method.

```python
button.grid(
	row=row,
	column=column,
)
```

The sticky option determines how a widget is aligned or stretched within its grid cell. By setting it to "nsew" (north, south, east, and west), we allow the button to fill its entire cell.

```python
button.grid(
	row=row,
	column=column,
	sticky="nsew",
)
```

We want some horizontal space between the movement buttons and the zoom buttons. To accomplish this, we'll use a conditional expression that sets padx to 10 if the column is 3 and 0 otherwise.

![Spacing between movement and zoom buttons](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/compass-spacing.webp)

```python
button.grid(
	row=row,
	column=column,
	sticky="nsew",
	padx=10 if column == 3 else 0
)
```

The last thing we need to do is make sure that the buttons can expand to occupy the available space. Since we're developing this for Android, we want the layout to adapt to different screen sizes rather than explicitly defining the width and height of each button.

We can use Tkinter's grid_columnconfigure and grid_rowconfigure methods to control how the columns and rows expand.

```python
for column in range(4):
			self.grid_columnconfigure(column)
			
for row in range(3):
			self.grid_rowconfigure(row)
```

Both methods have a weight option that determines how much of the additional available space each row or column receives.

```python
for column in range(4):
			self.grid_columnconfigure(column, weight=1)
			
for row in range(3):
			self.grid_rowconfigure(row, weight=1)
```

By assigning a weight of 1 to each row and column, we ensure that any additional space is distributed equally among the rows and among the columns. Since we previously set sticky to "nsew", the buttons will expand along with their respective grid cells.

Finally, back inside of the Root's __init__ method, we'll initialize and display the movement compass directly after the generate_map() call.

```python
self.movement_compass = MovementCompass(self)
self.movement_compass.pack(fill=BOTH, expand=True)
```

If you run the code, you should now be able to use the movement compass to move the player character and zoom in and out.

![Completed Android movement system](https://raw.githubusercontent.com/BriannaLadson/BL-Codes-Tutorials/main/python-tkinter-android-tile-based-movement/media/android-demo.gif)

## Complete Code

[View main.py](https://github.com/BriannaLadson/BL-Codes-Tutorials/blob/main/python-tkinter-android-tile-based-movement/main.py)

```python
from tkinter import *
import random

class Root(Tk):
	def __init__(self):
		super().__init__()
		
		self.min_tiles = 11
		self.max_tiles = 51
		self.map_size = 11
		
		self.tiles = []
		self.map = []
		
		self.player_x = self.max_tiles // 2
		self.player_y = self.max_tiles // 2
		
		self.canvas = Canvas(
			self,
			highlightbackground="black",
			highlightthickness=2
		)
		self.canvas.pack(fill=BOTH, expand=1)
		
		self.generate_map()
		
		self.movement_compass = MovementCompass(self)
		self.movement_compass.pack(fill=BOTH, expand=True)
		
		self.bind("<+>", self.zoom_in)
		self.bind("<minus>", self.zoom_out)
		
		self.bind("<Left>", self.move_left)
		self.bind("<Right>", self.move_right)
		self.bind("<Up>", self.move_up)
		self.bind("<Down>", self.move_down)
		
		self.bind("<Configure>", self.update_map)
		
	def generate_map(self):
		water_patches_num = 15
		
		blue_patches = []
		
		for _ in range(water_patches_num):
			w = random.randint(3, 7)
			h = random.randint(3, 7)
			
			x = random.randint(0, self.max_tiles - w)
			y = random.randint(0, self.max_tiles - h)
			
			blue_patches.append((x, x + w, y, y + h))
			
		for y in range(self.max_tiles):
			for x in range(self.max_tiles):
				tile_color = "green"
				
				for x0, x1, y0, y1 in blue_patches:
					if x0 <= x < x1 and y0 <= y < y1:
						tile_color = "blue"
						break
						
				self.map.append(tile_color)
				
	def update_map(self, event=None):
		self.canvas.update_idletasks()
		
		self.draw_tiles()
		self.draw_player()
		
	def draw_tiles(self):
		canvas_width = self.canvas.winfo_width()
		canvas_height = self.canvas.winfo_height()
		
		tile_width = canvas_width / self.map_size
		tile_height = canvas_height / self.map_size
		
		if not self.tiles:
			self.canvas.delete("tile")
			
			for sy in range(self.map_size):
				row = []
				
				for sx in range(self.map_size):
					tx = sx * tile_width
					ty = sy * tile_height
					
					rect = self.canvas.create_rectangle(
						tx, ty,
						tx + tile_width, ty + tile_height,
						tags="tile",
					)
					
					row.append(rect)
					
				self.tiles.append(row)
				
		half = self.map_size // 2
		
		for sy in range(self.map_size):
			for sx in range(self.map_size):
				wx = self.player_x - half + sx
				wy = self.player_y - half + sy
				
				if 0 <= wx < self.max_tiles and 0 <= wy < self.max_tiles:
					idx = wy * self.max_tiles + wx
					color = self.map[idx]
				else:
					color = "black"
					
				tx = sx * tile_width
				ty = sy * tile_height
				
				rect = self.tiles[sy][sx]
				
				self.canvas.coords(
					rect,
					tx, ty,
					tx + tile_width, ty + tile_height
				)
				
				self.canvas.itemconfig(rect, fill=color)
				
	def draw_player(self):
		tile_width = self.canvas.winfo_width() / self.map_size
		tile_height = self.canvas.winfo_height() / self.map_size
		
		player_scale = .5
		
		size = min(tile_width, tile_height) * player_scale
		r = size / 2
		
		center = self.map_size // 2
		
		cx = (center + .5) * tile_width
		cy = (center + .5) * tile_height
		
		if not hasattr(self, "player_item"):
			self.player_item = self.canvas.create_oval(
				cx - r, cy - r,
				cx + r, cy + r,
				fill="red"
			)
		else:
			self.canvas.coords(
				self.player_item,
				cx - r, cy - r,
				cx + r, cy + r
			)
			
		self.canvas.tag_raise(self.player_item)
		
	def zoom_in(self, event=None):
		self.map_size -= 2
		
		if self.map_size < self.min_tiles:
			self.map_size = self.min_tiles
			
		self.tiles = []
		self.update_map()
		
	def zoom_out(self, event=None):
		self.map_size += 2
		
		if self.map_size > self.max_tiles:
			self.map_size = self.max_tiles
			
		self.tiles = []
		self.update_map()
		
	def move_left(self, event=None):
		if self.player_x > 0:
			self.player_x -= 1
			
			self.update_map()
			
	def move_right(self, event=None):
		if self.player_x < self.max_tiles - 1:
			self.player_x += 1
			
			self.update_map()
			
	def move_up(self, event=None):
		if self.player_y > 0:
			self.player_y -= 1
			
			self.update_map()
			
	def move_down(self, event=None):
		if self.player_y < self.max_tiles - 1:
			self.player_y += 1
			
			self.update_map()
			
	def move_northwest(self, event=None):
		if self.player_x > 0 and self.player_y > 0:
			self.player_x -= 1
			self.player_y -= 1
			
			self.update_map()
			
	def move_northeast(self, event=None):
		if self.player_x < self.max_tiles - 1 and self.player_y > 0:
			self.player_x += 1
			self.player_y -= 1
			
			self.update_map()
			
	def move_southwest(self, event=None):
		if self.player_x > 0 and self.player_y < self.max_tiles - 1:
			self.player_x -= 1
			self.player_y += 1
			
			self.update_map()
			
	def move_southeast(self, event=None):
		if self.player_x < self.max_tiles - 1 and self.player_y < self.max_tiles - 1:
			self.player_x += 1
			self.player_y += 1
			
			self.update_map()
			
class MovementCompass(Frame):
	def __init__(self, parent):
		super().__init__(parent)
			
		directions = {
			"NW": (0, 0, parent.move_northwest),
			"N":  (0, 1, parent.move_up),
			"NE": (0, 2, parent.move_northeast),
			"W":  (1, 0, parent.move_left),
			"E":  (1, 2, parent.move_right),
			"SW": (2, 0, parent.move_southwest),
			"S":  (2, 1, parent.move_down),
			"SE": (2, 2, parent.move_southeast),
			"+":  (0, 3, parent.zoom_in),
			"-":  (1, 3, parent.zoom_out),
		}
		
		for direction, (row, column, command) in directions.items():
			button = Button(
				self,
				text=direction,
				command=command,
				repeatdelay=300,
				repeatinterval=100,
			)
			
			button.grid(
				row=row,
				column=column,
				sticky="nsew",
				padx=10 if column == 3 else 0
			)
			
		for column in range(4):
			self.grid_columnconfigure(column, weight=1)
			
		for row in range(3):
			self.grid_rowconfigure(row, weight=1)
			
if __name__ == "__main__":
	root = Root()
	root.mainloop()
```

## Conclusion

In this tutorial, we adapted a desktop 2D tile-based movement system for Android by adding diagonal movement and a responsive touch interface. We can now move the player in all 8 directions and zoom in and out by tapping or holding the buttons.

This movement compass can serve as a foundation for future mobile games built with Python and Tkinter.



## Links
- [Coding Videos](https://youtube.com/@blcodes1) — Watch videos exploring Python/Tkinter game development.
