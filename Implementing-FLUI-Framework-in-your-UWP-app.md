First, make sure your minimal SDK is set to: 17763 (Version 1809).

Add the following [NuGet package](https://www.nuget.org/packages/FluiFramework.UWP/0.0.22-alpha) to your project.

Next you'll need to reference the package in your **App.xaml**. _flui_ is a reference in your XAML to _FluiFramework.UWP.Core_.

    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <flui:FluiFrameworkThemeResources/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>

Now build the project and you should be ready to go! :)
If you reference one of the Styles displayed on the other pages they should be picked up by your app from the package.

Have fun! :)