This is an example application for the mod 

```java
public class ApplicationTest extends Application {

    @Override
    public void init() {
        Label test = new Label("Test", 50, 50);
        super.addComponent(test);
    }

    @Override
    public void load(NBTTagCompound tagCompound) {

    }

    @Override
    public void save(NBTTagCompound tagCompound) {

    }
}
```

In the mod we have a lot of components that you can use to create an application so if you want to look on all of them it is in `net.thegaminghuskymc.gadgetmod.api.app.components`

And this mod is in wip and may break in any future updates