每一个实体都有一个```TextureManager2D```来管理材质，它可以添加多种类型的二维材质。    
Every entity has a ```TextureManager2D``` to manage textures, which can contain different types of 2D textures.     

材质共有四种类型    
There are four kinds of textures.    
    
```SingleTexture2D```    
表示单张图片，在运行过程中始终不变    
represents a single static picture that will not change during game play    
    
```Animation```    
表示动画，类似于GIF，具有固定的帧数和帧率    
represent animations like GIFs that have specific frame counts and rates    
    
```Animation.Combined```    
表示连接后的动画，即几段不同帧率的动画拼接而成    
represent animations which is combined from different animations with different frame rates    
    
```VideoResource```    
表示视频，有固定帧数和帧率，可以带有声音，可能需要使用 ffmpeg 解码    
represent videos with specific frame counts and rates, sometimes also with sounds and may decode with ffmpeg    


