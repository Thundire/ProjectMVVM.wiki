# EnumBindingSourceExtension
enum:
`
namespace Common
{
  public enum Numbers { First, Second, Third }
}
`

using template:
`
public class ViewModel
{
  public Numbers Number { get; set; }
}
`

`<ListBox SelectedIndex="0"
          SelectedValue="{Binding Number}"
          ItemsSource="{Binding Source={enumToView:EnumBindingSourceExtension common:Numbers}}"/>
`