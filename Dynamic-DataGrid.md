## 1. Description
With this dataGrid, it's possible to add or remove columns dynamically, during the execution.

The screen below show a use of this dataGrid. Buttons offers the possibility to add, remove column and row.

See the DevApp application example wiich implement the component.

The component is MVVM compliant.

![dynDataGrid view example](https://github.com/yvlawy/MoellonToolkit/blob/master/Docs/Components/dynDataGrid-use-mainView.jpg)

## 2. How to use it

### 2.1. In the Xaml View
First, declare the Library containing the dynamic DataGrid in the view. On the example below, its a Window, but can be a UserControl. The component is defined in the Library: MoellonToolkit.CommonDlgs.Impl.

  <Window x:Class="DevApp.Views.MainWindow"
      ...
      moellontk:tc="clr-namespace:MoellonToolkit.CommonDlgs.Impl;assembly=MoellonToolkit.CommonDlgs.Impl"
    ...

Declare the component.

todo: 

### 2.2. In the ViewModel

The component is not so easy to re-use in an application. A better new version of the component is under build to improve it.


