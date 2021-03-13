https://github.com/godotengine/godot-demo-projects/blob/dc5c1016ce0963bd4aca7316264f270cca2c3910/gui/drag_and_drop/drag_drop_script.gd#L1
```
extends ColorPickerButton

func get_drag_data(_pos):
	# Use another colorpicker as drag preview.
	var cpb = ColorPickerButton.new()
	cpb.color = color
	cpb.rect_size = Vector2(50, 50)
	set_drag_preview(cpb)
	# Return color as drag data.
	return color


func can_drop_data(_pos, data):
	return typeof(data) == TYPE_COLOR


func drop_data(_pos, data):
	color = data
```


- Variant get_drag_data ( Vector2 position ) virtual
    - https://docs.godotengine.org/en/stable/classes/class_control.html#class-control-method-get-drag-data
    - ドラッグ側のデータを取得する
- void set_drag_preview ( Control control )
    - https://docs.godotengine.org/en/stable/classes/class_control.html#class-control-method-set-drag-preview
    - ドラッグ中のブレビューをセットする

- bool can_drop_data ( Vector2 position, Variant data ) virtual 
    - https://docs.godotengine.org/en/stable/classes/class_control.html#class-control-method-can-drop-data
    - ドロップ側でデータがドロップできるか判定する

- void drop_data ( Vector2 position, Variant data ) virtual
    - https://docs.godotengine.org/en/stable/classes/class_control.html#class-control-method-drop-data
    - データをドロップした際の処理

What is virtual function?

https://docs.godotengine.org/en/latest/tutorials/scripting/overridable_functions.html#overridable-functions
```
Overridable functions
Godot's Node class provides virtual functions you can override to update nodes every frame or on specific events, like when they enter the scene tree.
```
