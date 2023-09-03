1. 圆周率库的渲染器只适用于实体，如生物、矿车、船、掉落物等。你需要先创建实体。你可以从任意现有的抽象类（如 ```LivingEntity```）中继承。    
The renderers of PiLib is only for entities like mobs, minecarts, boats and drops. So you need to create an entity first. You should extend existing entity classes like ```LivingEntity```.
```
public class MyEntity extends LivingEntity{
    private Texture2DManager manager;

    public Texture2DManager getTexture2DManager(){
        return manager;
    }
}
```
2. 
```Texture2DManager```, is a class to manage all 2D textures for the entity.