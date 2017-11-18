## TabControl with closable TabItem Headers

### 1.Description, Example
MoellonToolKit provides a TabControl with closable TabItem Headers.
Its possible to use this TabControl with or without standart (unclosable) TabItems.
	
The example following implements a tabControl with 3 standart tabItems and 2 closeable TabItems:

![The Information dialog box](https://github.com/yvlawy/MoellonToolkit/blob/master/Docs/Components/dynamicTabControl.jpg)

The image below shows one closeable TabItem having the mouse focus: 

![The Information dialog box](https://github.com/yvlawy/MoellonToolkit/blob/master/Docs/Components/dynamicTabControl-highlight.jpg)

Now, the image below shows the third tabItem removed because the user closed it:

![The Information dialog box](https://github.com/yvlawy/MoellonToolkit/blob/master/Docs/Components/dynamicTabControl-tabItemClosed.jpg)

For more details, see the application sample named DevApp provided in the solution in the Dev folder.

### 2.How to use it

First, declare the Library containing the TabControl in the view. On the example below, its a Window, but can be a UserControl. The component is defined in the Library: MoellonToolkit.CommonDlgs.Impl.
 
    <Window x:Class="DevApp.Views.MainWindow"
          ...
          xmlns:tc="clr-namespace:MoellonToolkit.CommonDlgs.Impl;assembly=MoellonToolkit.CommonDlgs.Impl"
        ...