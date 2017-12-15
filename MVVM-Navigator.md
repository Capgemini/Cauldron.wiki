# Navigator
![](https://raw.github.com/Capgemini/Cauldron/master/images/navigator.JPG)
The [__Navigator__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_Navigation_Navigator.htm) handles the creation of new windows in a [non-single-page](https://capgemini.github.io/Cauldron/win32/html/P_Cauldron_XAML_ApplicationBase_IsSinglePage.htm) application. This also includes the creation of modal pop-up that can return results. A viewmodel that is meant to return result has to implement the [IDialogViewModel<TResult>](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_ViewModels_IDialogViewModel_1.htm) interface.
<br/>
The [__Navigator__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_Navigation_Navigator.htm) will also take care of creating the associated view of the viewmodel. There are several ways to associate a view to a viewmodel.
* Using the [__View__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_ViewAttribute.htm) attribute - You can directly specify in the ViewModel which view is to use. The [__ViewAttribute__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_ViewAttribute.htm) accepts System.Type and also contract names defined by [__ComponentAttribute__](https://capgemini.github.io/Cauldron/netstandard/html/3a0ec60a-9295-449f-4dff-5c0c1a446c58.htm).
* Naming Convention - The viewmodel has to have the ViewModel suffix, while the View has the View suffix.<br/>Examples: _MyViewModel -> MyView, MainViewModel -> MainView, SupplierSelectionViewModel -> SupplierSelectionView_
* DataTemplate - The [__Navigator__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_Navigation_Navigator.htm) uses the __[CauldronTemplateSelector](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_CauldronTemplateSelector.htm)__ to select the datatemplate for the viewmodel. The datatemplate key has to follow the following naming convention: View_[ViewModelName]<br/>
Examples: _View_MyViewModel, View_MainViewModel, View_SupplierSelectionViewModel_

## Usage example
```cs
this.Navigator.NavigateAsync<MainViewModel>();
```
or
```cs
this.Navigator.NavigateAsync(typeof(MainViewModel));
```
or
```cs
this.Navigator.NavigateAsync(Assemblies.GetTypeFromName("MainViewModel"));
```
The navigator also accepts parameters:
```cs
this.Navigator.NavigateAsync<MainViewModel>("A parameter", 42);
```

## Sample project
[Win32_WPF_Navigator.csproj](https://github.com/Capgemini/Cauldron/tree/master/Samples/Win32_WPF_ParameterPassing)
# Navigator - SinglePage
If the applciation's [__IsSinglePage__](https://capgemini.github.io/Cauldron/win32/html/P_Cauldron_XAML_ApplicationBase_IsSinglePage.htm) property is set to true, a more specialized navigator is used; the [__NavigatorSinglePage__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_Navigation_NavigatorSinglePage.htm) class.
<br/>
The navigator will be interacting with the [__NavigationFrame__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_Controls_NavigationFrame.htm) to handle the viewmodels. If a new viewmodel is loaded the previous viewmodel is disposed, but its type and call arguments are cache. This will be used if the user wants to go back to the previous page.