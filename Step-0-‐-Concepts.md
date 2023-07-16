1. ```Renderable2D``` is an interface implemented on entities that uses 2D renderers. It provides interfaces for those entities.
2. ```Texture2D``` is an interface indicating 2D textures for those entities. There are four kinds of Texture2D: ```SingleTexture2D```, ```Animation2D```, ```Animation2D.Combined```, ```VideoResource```
3. ```SingleTexture2D``` is similar to normal textures, which has ONLY ONE frame in the texture, but it is specified for those 2D entities.
4. ```Animation2D``` is a kind of texture that has multiple frames which will play sequentially. It has a particular frame rate and frame count.
5. ```Animation2D.Combined``` is an extended version of ```Animation2D```, which allows you to combine multiple animations together and play sequentially.
6. ```VideoResource``` refers to an video with sound. The video will be decoded locally.
7. ```Renderer2D``` is a renderer for all 2D entities that implement the interface ```Renderable2D```.
8. ```RenderSetting``` determines the orientation and faces of the texture.
9. ```TextureSetting``` determines the details of the texture like the size and offset.
