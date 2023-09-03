1. 圆周率库的渲染器只适用于实体，如生物、矿车、船、掉落物等。你需要先创建实体，同时这个实体需要实现 ```Renderable2D``` 接口以及其对应的方法，它表示这个实体需要采用二维渲染。    
The renderers of PiLib is only for entities like mobs, minecarts, boats and drops. So you need to create an entity first. Meanwhile, this entity need to implement ```Renderable2D```, an interface indicating 2D rendering, and create corresponding methods.
```
public class MyEntity extends LivingEntity implements Renderable2D{
    private Texture2DManager manager;

    public Texture2DManager getTexture2DManager(){
        return manager;
    }
}
```
2. 
```Texture2DManager```, is a class to manage all 2D textures for the entity.