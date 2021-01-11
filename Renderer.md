The `Renderer` class is the main class used to render objects.

```
const r = new Renderer(screen, camera, inputHandler,
	options = {
		mono: false,
		lighting: constants.BLINN_PHONG,
		culling: true,
		posterization: false,
	}
);
```
It takes four arguments:
 - `screen` - An instance of the `Screen` class
 - `camera` - An instance of the `Camera` class
 - `inputHandler` - A valid input handler. See the [`Input`](https://github.com/CaterpyOwO/mjsr/wiki/Input) page.
 - `options` - Additional rendering options:
   - `mono` - Convert image to mono
   - `posterization` - Posterize rendered image
   - `culling` - Enable face culling
   - `lighting` - Lighting mode. See [`constants.js`](https://github.com/CaterpyOwO/mjsr/blob/master/src/core/constants.js) for possible modes.

```ts
export class Renderer {
    /**
     * Creates a new Renderer
     *
     * @constructor
     *
     * @param {Screen} [screen=new Screen()] - The screen to render to
     * @param {Camera} [camera=new Camera()] - The camera
     * @param {Object} [inputHandler=new Input.None()] - Input handler
     *
     * @param {Object} [options={ mono: false, lighting: constants.BLINN_PHONG, culling: true, posterization: false }] - Additional rendering options
     * @param {Number} [options.lighting=mjsr.BLINN_PHONG] - Change lighting modes
     * @param {Boolean} [options.culling=true] - Enable face culling
     *
     * @param {Boolean} [options.mono=false] - Convert image to mono
     * @param {Boolean} [options.posterization=false] - Posterize rendered image
     *
     * @returns {Renderer}
     */
    constructor(screen?: any, camera?: any, inputHandler?: Object, options?: {
        lighting: number;
        culling: boolean;
        mono: boolean;
        posterization: boolean;
    });
    options: {};
    screen: any;
    camera: any;
    input: Object;
    dt: number;
    last: number;
    /**
     * Setup the renderer's scene
     *
     * @param {Object[]} scene - An array of Objects
     */
    setup(scene: Object[]): void;
    scene: Object[];
    meshes: any[];
    primitives: Set<any>;
    shaders: {};
    /**
     * Draws the frame
     */
    draw(): void;
    /**
     *
     * Update the renderer
     *
     * @param {DOMHighResTimeStamp} now - The timestamp
     */
    update(now: DOMHighResTimeStamp): void;
}
```