* **Encoding**: UTF-8
* **Parsing**: JSON
* **Description**:

We create a protocol for movement. To use this optimally you should also adhere to the [object creation protocol](https://github.com/Squarific/Game-Of-Everything/wiki/protocol-object-creation).

* **How to use**:

We send an object every time your speed changes.    

The object contains the property type which is a string with the constant value "move".    

It should also contain the property ID which is a random string that identifies your object.    

The position property is an object, it can have an x, y or z property for one of the dimensions. They are ints/floats of your position in units. Most often pixels. When a dimension isn't there it should remain unchanged. Dimensions should always be initialized at 0.

This speed is measured in units/ms where units most often are pixels. It should have the same dimensions as your position. If someone does not have the speed property set or didn't specify one of the dimensions it should be interpreted as a speed of 0.

EDIT: rotation for 2D objects should be around the third axis only. A rotation of 0 degrees means the object is looking along the "y" axis. A rotation of 90 degrees means the object is looking along the "x" axis. This corresponds to a rotation around the "z" axis, where "z" is going deeper into the monitor (right-handed coordinate system)

* **Example**:

`{"type: "move", "id": "MYRANDOMID", "position": {"x": 500, "y": 429}, "speed": {"x": 0.2, "y": 0.3}, "rotation": {"z": 180}}`