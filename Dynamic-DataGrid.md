## 1. Description
With this dataGrid, it's possible to add or remove columns dynamically, during the execution.

The screen below show a use of this dataGrid. Buttons offers the possibility to add, remove column and row.

See the DevApp application example witch implements the component.

The component is MVVM compliant.

![dynDataGrid view example](https://github.com/yvlawy/MoellonToolkit/blob/master/Docs/Components/dynDataGrid-use-mainView.jpg)

## 2. How to use it

### 2.1. Xaml View: Declare the Library 
The first step is to declare the library containing the dynamic DataGrid in the view. On the example below, its a Window, but it can be a UserControl. The component is defined in the library: MoellonToolkit.CommonDlgs.Impl.

    <Window x:Class="DevApp.Views.MainWindow"
        ...
        moellontk:tc="clr-namespace:MoellonToolkit.CommonDlgs.Impl;assembly=MoellonToolkit.CommonDlgs.Impl"
        ...

### 2.2. Declare the link View-ViewModel of the dynamic grid
Two ways are possible to do that: declare the link in the application resource file , or in each view using the grid.

### 2.2.1. Declare it in the application resource file
With this method, you have to declare the link only one time in the application for all use of the component.

    <DataTemplate DataType="{x:Type tc:DynDataGridVM}">
      <tc:DynDataGridView />
    </DataTemplate>

### 2.2.2. Declare it in each view using the component
With this method, you must declare the link in each view using the dynamic datagrid.

    <!-- declare this for the dynamic dataGrid component -->
    <UserControl.Resources>
       <DataTemplate DataType="{x:Type tc:DynDataGridVM}">
          <tc:DynDataGridView />
       </DataTemplate>
    </UserControl.Resources>

### 2.3. Xaml View: use the dynamic grid

todo

### 2.4. ViewModel: use the dynamic grid

todo


