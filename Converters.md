# Enum Converters
## EnumBindingSourceExtension
data:

`
namespace Common
{
  public enum Numbers { First, Second, Third }
}
`

`
public class ViewModel
{
  public Numbers Number { get; set; }
}
`

using template:


`<ListBox SelectedIndex="0"
          SelectedItem="{Binding Number}"
          ItemsSource="{Binding Source={enumToView:EnumBindingSource common:Numbers}}"/>
`

## EnumConverter
data:

`
namespace Common
{
  public enum Numbers 
  {
    [Description("First")]
    First,
    [Description("Second")]
    Second,
    [Description("Third")]
    Third 
  }
}
`

`
public class ViewModel
{
  public Numbers Number { get; set; }
}
`

using template:

`
 <Window.Resources>
   <enumToView:EnumConverter x:Key="EnumConverter"/>
 </Window.Resources>
`

`<ListBox SelectedIndex="0"
          SelectedValue="{Binding Number, Converter={StaticResource EnumConverter}, ConverterParameter={x:Type common:Numbers}}"
          ItemsSource="{Binding Source={enumToView:EnumToItemsSource {x:Type common:Numbers}}}"/>
`
