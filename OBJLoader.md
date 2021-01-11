Use the `OBJLoader` class to load a .obj file, and parse it into a `Object3d`.
```ts
export class OBJLoader {
    /**
     *
     * @param {String} url - The URL of the .obj file
     * @param {Number} [normals=mjsr.CLOCKWISE] - The order of the normals
     * @param {Object3d} [object=new Object3d([0, 0, 0], constants.TRIANGLES, true)] - The object to which the data should be appended
     * @param {Material} [material=new Material("#fff", 128)] - The material that should be used to draw the object
     *
     * @returns {OBJLoader}
     */
    constructor(url: string, normals?: number, object?: any, material?: any);
    url: string;
    object: any;
    normals: number;
    /**
     * Load and parse the .obj
     *
     *  @returns {Object3d}
     */
    load(): any;
    loadFile(): Promise<string>;
}
```