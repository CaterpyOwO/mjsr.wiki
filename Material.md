Instead of a `colours` property, an Object can have a `materials` array.
Materials can be used only for the `triangles` primitive.

When extending the `Object3d` primitive, make sure you set the `materials` argument to `true` on the `super()` call.

```js
class Cube extends mjsr.Object3d {
	constructor(coords = [0, 0, 0]) {
		super(coords, "triangles", true);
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

		this.materials = [
			new mjsr.Material("#0ff", 32), 
			new mjsr.Material("#0f0", 16), 
			new mjsr.Material("#f0f", 24), 
			new mjsr.Material("#00f", 48), 
			new mjsr.Material("#ff0", 128), 
			new mjsr.Material("#f00", 64)
		]; 
	}
}
```

This is the `Materials` constructor:
```js
export class Material {
    constructor(colour: string, shinyness?: number);
    colour: string;
    shinyness: number;
}
```