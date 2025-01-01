# PainterTypes
if layer is "hud" then the renderObject will be rendered on the hud(hot bar) layer.

if layer is "screen" then the renderObject will be rendered on the screen(inventory gui) layer.

if step is "aboveAll" then the renderObject will be rendered above all other renders in this layer.

if step is "belowAll" then the renderObject will be rendered below all other renders in this layer.

## renderJSTexture
```
Painter.paint(
    {
        test: {
            type: "renderJSTexture",
            texture: "minecraft:textures/item/apple.png",
            //optional 
            layer: "hud",
            //optional
            step: "aboveAll",
            x: 0,
            y: 300,
            //optional
            z: 200,
            //optional
            rotation: 0,
            //optional
            rotationCenter: {
                x: 8,
                y: 8
            },
            //optional
            scale: {
                x: 8,
                y: 8
            },
            //optional
            uOffset: 0,
            //optional
            vOffset: 0,
            //optional
            uWidth: 16,
            //optional
            vHeight: 16
        }
    }
)
```

## renderJSText
this type is be similar to "text",but can select layer.

```
Painter.paint({
    last_message: {
        type: 'renderJSText',
        layer: "hud",
        step: "aboveAll",
        text: 'No last message',
        scale: 1.5,
        x: 0,
        y: 0,
        rotation:3.14,
        alignX: 'left',
        alignY: 'bottom'
    }
})
```

## renderJSItem

this type is be similar to "item",but can select layer.

```
Painter.paint({
    itemTest: {
        type: 'renderJSItem',
        item: "minecraft:diamond",
        layer: "hud",
        step: "aboveAll",
        x: 100,
        y: 100,
        rotation:3.14,
        w:16
    }
})
```