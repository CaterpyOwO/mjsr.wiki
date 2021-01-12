```ts
export class Screen {
    /**
     * Creates a new Screen that handles canvas resizing
     *
     * @constructor
     *
     * @param {Object} size - The size of the canvas to create
     * @param {Number} [size.width=640] - The width of the canvas in pixels
     * @param {Number} [size.height=480] - The height of the canvas in pixels
     *
     * @param {HTMLElement} [parent=document.body] - The parent  to which the canvas should be attached to.
     *
     * @param {HTMLCanvasElement} [canvas=document.createElement("canvas")] - The canvas
     * @returns {Screen}
     */
    constructor(size?: {
        width: number;
        height: number;
    }, parent?: HTMLElement, canvas?: HTMLCanvasElement);
    canvas: HTMLCanvasElement;
    gl: WebGLRenderingContext;
    parent: HTMLElement;
    fullscreen(): Screen;
    fillParent(): Screen;
    square(dimens: any): Screen;
    rect(w: any, h: any): Screen;
}
```