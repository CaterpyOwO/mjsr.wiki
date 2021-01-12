```ts
export class Camera {
    /**
     * Creates a new Camera
     *
     * @constructor
     *
     * @param {Object[3]} [position=[0,0,0]] - The position of the camera in world space
     * @param {Object[3]} [rotation=[0,0,0]] - The rotation of the camera
     * @param {Number} [fov=45] - The field of view of the camera
     * @returns {Camera}
     */
    constructor(position?: any, rotation?: any, fov?: number);
    pos: any;
    rot: any;
    fov: number;
    model: any;
    view: any;
    projection: any;
    vp(canvas: any): any;
    modelit(): any;
}
```