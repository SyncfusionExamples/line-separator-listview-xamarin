**[View document in Syncfusion Xamarin Knowledge base](https://www.syncfusion.com/kb/12179/how-to-add-a-separator-between-items-in-a-xamarin-forms-listview-sflistview)**

## Sample

```xaml
<ContentPage.Resources>
    <ResourceDictionary>
        <local:SeparatorVisibilityConverter x:Key="separatorVisibilityConverter"/>
    </ResourceDictionary>
</ContentPage.Resources>

<syncfusion:SfListView x:Name="listView" AutoFitMode="Height" DragStartMode="OnHold" ItemsSource="{Binding BookInfo}">
    <syncfusion:SfListView.ItemTemplate>
        <DataTemplate>
            <code>
            . . .
            . . .
            <code>
            <BoxView IsVisible="{Binding .,Converter={StaticResource separatorVisibilityConverter}, ConverterParameter={x:Reference Name=listView}}" BackgroundColor="#93abd3" HeightRequest="1"/>
        </DataTemplate>
    </syncfusion:SfListView.ItemTemplate>
</syncfusion:SfListView>

C#:
public class SeparatorVisibilityConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        var listView = parameter as SfListView;

        if (value == null)
            return false;

        return listView.DataSource.DisplayItems[listView.DataSource.DisplayItems.Count - 1] != value;
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        throw new NotImplementedException();
    }
}
```