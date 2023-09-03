```
// 1. 实体类实现 "Renderable2D" 接口
//    Implement the interface "Renderable2D" for entity
public class MyEntity extends LivingEntity implements Renderable2D {
    // 2. 按照 IDE 的提示创建必要的方法和字段
    //    Create necessary methods and fields
    protected final Texture2DManager manager = new Texture2DManager(this,0);
    
    @Override
    public Texture2DManager getTexture2DManager() {
        return manager;
    }
}
```
```
// 2. 创建渲染器，继承自 "Renderer2D"
//    Create renderers, which should extends "Renderer2D"

public class MyEntityRenderer extends Renderer2D<MyEntity> {
    public MyEntityRenderer(EntityRendererProvider.Context pContext) {
        super(pContext);
    }
}
```
```
// 3. 注册渲染器
//    Register renderers
public class EventHandler {
    @SubscribeEvent
    public static void onRegisterRenderers(EntityRenderersEvent.RegisterRenderers event){
        event.registerEntityRenderer(EntityRegistry.MY_ENTITY.get(), MyEntityRenderer::new);
    }
}
// 4. 记得把事件类注册到事件总线上
      Remember to register the event to event bus
public class MyMod {
    
    public MyMod() {

        // 以下两句二选一 Choose one of two following statements
        MinecraftForge.EVENT_BUS.register(EventHandler.class); // 不要重复写  Do not duplicate this statement
        MinecraftForge.EVENT_BUS.addListener(EventHandler::onRegisterRenderers);
    }
}

```