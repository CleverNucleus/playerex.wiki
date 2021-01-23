# Registering A New Page

In the *Player Attributes* screen, you'll notice that by default there are two tabs, where one tab shows a screen with most of the default attributes and levelling, and the other tab displays a screen with resistance attributes (such as Knockback Resistance).

The PlayerEx API allows you to add a new tab (like creative tabs). Tabs are created when a new **Page** is registered. Pages are extensions of `net.minecraft.client.gui.screen.Screen`, and allow the dev to do whatever they want on their page, much the same as a screen.

First we need to create a new page:

```
public class ManaPage extends Page {
    public static final ResourceLocation MANA_PAGE = new ResourceLocation(MyMod.MODID, "mana_page");
    
    public ManaPage() {
        super(new TranslationTextComponent(MyMod.MODID + ".page.mana"));
    }
    
    @Override
    public ItemStack displayStack() {
        return new ItemStack(Items.GLASS_BOTTLE);
    }
    
    @Override
    public void render(MatrixStack stack, int mouseX, int mouseY, float partialTicks) {
        super(stack, mouseX, mouseY, partialTicks);
        
        // draw highest level gui -> things like tooltips
    }
    
    @Override
    public void drawGuiContainerForegroundLayer(MatrixStack stack, int mouseX, int mouseY) {
        // draws the pages title
        this.font.drawString(stack, this.title.getString(), 9F, 9F, 4210752);
        
        // draw gui.. things like text or rects
    }
}
```

This creates a page with a tab item *Glass Bottle* and a title. It's up to you to know how to display things correctly on a screen after. We need to add an entry to our lang file, `en_us.json`:

```
"mymod.page.mana": "Mana Page"
```

Next we need to register the page. We do this using `ClientReg#registerPage` - this is also called in the `FMLClientSetupEvent` event:

```
public static void clientSetup(final net.minecraftforge.fml.event.lifecycle.FMLClientSetupEvent event) {
    event.enqueueWork(() -> ClientReg.registerPage(ManaPage.MANA_PAGE, new ManaPage()));
}
```


The page is now registered, and anything you can display on a `Screen` you can display on your `Page`.
