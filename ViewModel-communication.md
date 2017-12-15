## MessageManager
![](https://raw.github.com/Capgemini/Cauldron/master/images/messagemanager.JPG)
Some scenrios requires a ViewModel to be able to trigger or message other ViewModels to do something like updating. This can be done using the [__MessageManager__](https://capgemini.github.io/Cauldron/netstandard/html/19239cf0-f3d7-c18e-b494-d3c4006d6190.htm). Sure, you can actually hard-wire your ViewModels, but if we are talking about windows, that does not know their instances, things can get messy very fast.
<br/>
In order for the ViewModels to receive messages from the [__MessageManager__](https://capgemini.github.io/Cauldron/netstandard/html/19239cf0-f3d7-c18e-b494-d3c4006d6190.htm), they have to subscribe. The sender itself do no need a subscription. Every message type requires its own argument type which derives from the [__MessagingArgs__](https://capgemini.github.io/Cauldron/netstandard/html/c3d4f70f-3e72-601d-87dd-59f6adc5dfc8.htm) class. Only the viewmodels that subscribed to that specific messaging argument will receive a message.
## ViewModel Children
Sometimes it is very impractical to use the [__MessageManager__](https://capgemini.github.io/Cauldron/netstandard/html/19239cf0-f3d7-c18e-b494-d3c4006d6190.htm). One of these scenarios would be if you have a ViewModel with a collection, which could contain a lot of items that are able to change the parents __IsLoading__ and __IsChanged__ status. Cauldron offers a solution for this certain case: the [__RegisterChildrenAttribute__](https://capgemini.github.io/Cauldron/win32/html/T_Cauldron_XAML_ViewModels_RegisterChildrenAttribute.htm).
```cs

[RegisterChildren]
public ObservableCollection<BankAccountViewModel> BankAccounts {get; private set;} = new ObservableCollection<BankAccountViewModel>(); 

```
