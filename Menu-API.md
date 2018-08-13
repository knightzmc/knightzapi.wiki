# The Menu API
**KnightzAPI has a powerful Menu API for creating rich Inventory displays, which are the main focus of UI in most Minecraft servers**
The relevant classes can be found under `uk.knightz.menu`.
The API supports a near infinite hierarchy of a parent Menu and many SubMenus, which can also have SubMenus, and so on.
 **Coming soon: a lightweight method of dependency injection to SubMenus upon clicking a button.**

## The Menu Hierarchy
As said, every Menu hierarchy starts with an instance of Menu. This is the main menu, and is typically the one opened on a command or event, although nothing forces you to start with the main menu. 
Next comes an almost infinite amount of SubMenus. Each SubMenu requires a parent Menu to be instantiated, and while it can be opened manually, it's typically opened by the user clicking on a button (see OpenSubMenuButton for a handy boilerplate). Each SubMenu can have child SubMenus, and so on. Therefore while one Menu can only have 2 million SubMenus (Integer.MAX_VALUE) for the internal List object, that can then have another 2 million children and so on.