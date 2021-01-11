## Overview

All objects in the `scene` array should have at these four properties:

-   `coords` - The coordinates of the object in model space. Should be an array with three elements: `[x, y, z]`
-   `primitive` - The primitive type which should be drawn: "triangles" | "lines" | "points"
-   `verts` - The vertices of the object in model space. Should be an array of arrays with three elements: `[x, y, z]`
-   `colours` - The colours of the faces of the object. Should be an array of HEX colours.

In case of `triangles` you should also include:

-   `faces ` - The faces of the object. Should be an array of arrays with four elements: `[i1, i2, i3, c]`, where
    -   `i1`, `i2`, and `i3` are the indices of the vertices of the triangle.
    -   `c` is the index of the colour in the `colours` array, or the index of the material in the `materials` array.

In case of `lines` you should include:

-   `edges ` - The edges of the object. Should be an array of arrays with three elements: `[i1, i2, c]`, where
    -   `i1`, `i2` are the indices of the vertices of the line.
    -   `c` is the index of the colour in the `colours` array.

While in case of `points` no other properties are required, although each element of the `verts` array should have an additional property:

-   `verts` - The vertices of the object in model space. Should be an array of arrays with three elements: `[x, y, z, c]`, where
    -   `x`, `y`, and `z` are the coordinates of the vertex.
    -   `c` is the index of the colour in the `colours` array.

## Examples

An Object can either be just a plain JavaScript object like so:
```js
{
	"coords":[0,0,0],
	"primitive":"lines",
	"verts":[[-1,-1,-1],[1,-1,-1],[1,1,-1],[-1,1,-1],[-1,-1,1],[1,-1,1],[1,1,1],[-1,1,1]],
	"edges":[[0,1,0],[1,2,0],[2,3,1],[3,0,1],[4,5,2],[5,6,2],[6,7,3],[7,4,3],[0,4,4],[1,5,4],[2,6,5],[3,7,5]],
	"colours":["#0ff","#0f0","#f0f","#00f","#ff0","#f00"]
}
```

Or you can spice it up with a class constructor:

```js
class Cube {
	constructor(coords = [0, 0, 0]) {
		let [x, y, z] = coords;

		this.coords = coords;

		this.primitive = "triangles";

		this.verts = [
			[x - 1, y - 1, z - 1],
			[x + 1, y - 1, z - 1],
			[x + 1, y + 1, z - 1],
			[x - 1, y + 1, z - 1],
			[x - 1, y - 1, z + 1],
			[x + 1, y - 1, z + 1],
			[x + 1, y + 1, z + 1],
			[x - 1, y + 1, z + 1],
		];

		this.faces = [
			[0, 1, 2, 0],
			[2, 3, 0, 0],

			[1, 5, 6, 1],
			[6, 2, 1, 1],

			[4, 5, 1, 2],
			[1, 0, 4, 2],

			[6, 5, 4, 3],
			[4, 7, 6, 3],

			[7, 4, 0, 4],
			[0, 3, 7, 4],

			[2, 6, 7, 5],
			[7, 3, 2, 5],
		];

		this.colours = ["#0ff", "#0f0", "#f0f", "#00f", "#ff0", "#f00"];
	}
}
```

Both of the above are perfectly valid, but the recommended way is to extend the `mjsr.Object3d` class:

```js
class Cube extends mjsr.Object3d {
	constructor(coords = [0, 0, 0]) {
		super(coords, "triangles");
		let [x, y, z] = coords;

		this.verts = [
			[x - 1, y - 1, z - 1],
			[x + 1, y - 1, z - 1],
			[x + 1, y + 1, z - 1],
			[x - 1, y + 1, z - 1],
			[x - 1, y - 1, z + 1],
			[x + 1, y - 1, z + 1],
			[x + 1, y + 1, z + 1],
			[x - 1, y + 1, z + 1],
		];

		this.faces = [
			[0, 1, 2, 0],
			[2, 3, 0, 0],

			[1, 5, 6, 1],
			[6, 2, 1, 1],

			[4, 5, 1, 2],
			[1, 0, 4, 2],

			[6, 5, 4, 3],
			[4, 7, 6, 3],

			[7, 4, 0, 4],
			[0, 3, 7, 4],

			[2, 6, 7, 5],
			[7, 3, 2, 5],
		];

		this.colours = ["#0ff", "#0f0", "#f0f", "#00f", "#ff0", "#f00"];
	}
}
```

This way all the properties of the object will be initialized for you, so you can directly use `Array.push()` on any array without having to set it to an array.

```ts
export class Object3d {
    /**
     * Creates a new instance of Object3d from a JavaScript Object
     *
     * @param {Object} object - The Object
     */
    static from(object: Object): Object3d;
    /**
     *
     * @param {Object[3]} [coords=[0,0,0]] - The position of the object.
     * @param {Number} [primitive=mjsr.TRIANGLES] - The primitive the object should be rendered with
     * @param {Boolean} [materials=false] - Use materials instead of colours
     *
     * @returns {Object3d}
     */
    constructor(coords?: any, primitive?: number, materials?: boolean);
    coords: number[3];
    primitive: number;
    verts: number[];
    edges: number[];
    faces: number[];
    materials: any[];
    colours: any[];
    generateMesh(): any[];
}
```