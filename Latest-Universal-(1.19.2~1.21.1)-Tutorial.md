# Start

You need to go to the API folder or use probejs to learn about the API methods available,example [IGuiRenderHelper](https://github.com/ch1335/RenderJS/blob/forge-1.20.1/src/main/java/com/chen1335/renderjs/API/IGuiRenderHelper.java)

# Gui Render

use event : RenderJSEvents.onGuiPostRender or RenderJSEvents.onGuiPreRender.

for example :

```
RenderJSEvents.onGuiPostRender(event => {
    event.drawTexture("minecraft:textures/item/apple.png", 0, 0, 16, 16)
    event.drawTexture("minecraft:textures/item/apple.png", 16, 0, 16, 16,0,0,8,16)
    event.drawString(Component.string("aaa"), 0, 0, 255, 255, 255, 255)

})
```
![image](https://github.com/user-attachments/assets/391f1cf0-ca3f-4d94-a63a-c33d824def45)

event available APIs : IGuiRenderHelper, IGuiRenderEvent , IRenderJSPoseStackHelper


# LevelRender

use RenderJSEvents.onLevelRender

```
RenderJSEvents.onLevelRender(event => {
    //Selection Stage
    if (event.stage == RenderJSLevelRenderStage.AFTER_ENTITIES) {
        //setColor
        event.setColor(255, 255, 255, 200)
        //setRenderType
        event.setTranslucentBlockRenderType()
        //enableBlend
        RenderJSRenderSystem.enableBlend()
        //enableDepthTest
        RenderJSRenderSystem.enableDepthTest()
        //Position conversion
        event.transformerCamera(event.poseStack, event.camera)
        event.transformerToBlockPose(event.poseStack, BlockPos.ZERO)


        event.pushPose()
        // if you want render Texture or string you will need this,why? i dont know!
        event.scale(-1, -1, 1)
        event.drawTexture("minecraft:textures/item/apple.png", 0, 0, 16, 16)

        event.popPose()
        //renderblock

        event.renderSingleBlock(Blocks.DIAMOND_BLOCK.defaultBlockState(), event.poseStack)
        //restColor
        event.restColor()
    }
})
```

![image](https://github.com/user-attachments/assets/a57129bb-0608-4506-8e82-dcf510fad364)

# RegisterItemDecoration

```
RenderJSEvents.RegisterItemDecorations(event => {
    event.registerForAllItem(context => {
        if (!context.itemStack.isEmpty()) {
            context.renderGuiItem(Items.APPLE.defaultInstance, context.xOffset, context.yOffset)

        }
    })
    event.register(Items.DIAMOND,context=>{
        
    })
})
```

context available APIs : IGuiRenderHelper, IRenderJSPoseStackHelper