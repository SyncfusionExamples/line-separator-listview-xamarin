# How to add Line Separator in ListView Xamarin
This example demonstrates how to add a separator between items in Xamarin.Forms ListView.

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
                <StackLayout>
                    <Grid Padding="10">
                        <Grid.RowDefinitions>
                            <RowDefinition Height="0.4*" />
                            <RowDefinition Height="0.6*" />
                        </Grid.RowDefinitions>
                        <Label x:Name="label" Text="{Binding BookName}" FontSize="21" FontAttributes="Bold"/>
                        <Label Grid.Row="1" Text="{Binding BookDescription}" FontSize="15"/>
                    </Grid>
                    <BoxView IsVisible="{Binding .,Converter={StaticResource separatorVisibilityConverter}, ConverterParameter={x:Reference Name=listView}}" BackgroundColor="#93abd3" HeightRequest="1"/>
                </StackLayout>
            </DataTemplate>
        </syncfusion:SfListView.ItemTemplate>
    </syncfusion:SfListView>
```

**[View document in Syncfusion Xamarin Knowledge base](https://www.syncfusion.com/kb/12179/how-to-add-a-separator-between-items-in-a-xamarin-forms-listview-sflistview)**

## Requirements to run the demo

* [Visual Studio 2017](https://visualstudio.microsoft.com/downloads/) or [Visual Studio for Mac](https://visualstudio.microsoft.com/vs/mac/)
* Xamarin add-ons for Visual Studio (available via the Visual Studio installer).

## Troubleshooting

### Path too long exception

If you are facing path too long exception when building this example project, close Visual Studio and rename the repository to short and build the project.