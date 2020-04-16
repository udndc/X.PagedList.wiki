## You must add a reference to assembly 'netstandard'
As described in this [issue](https://github.com/dncuug/X.PagedList/issues/186) for .NET 4x based project you can receive this error:
![](https://user-images.githubusercontent.com/62657121/77548126-b2388680-6ee0-11ea-850e-aa72aedbb7f7.png)

This is [known problem](https://github.com/dotnet/standard/issues/542#issuecomment-339328208) in .NET and can be solved as [described here](https://github.com/dotnet/standard/issues/542#issuecomment-339328208):
```
  <system.web>
    <compilation debug="true" targetFramework="4.7.1" > 
      <assemblies> 
        <add assembly="netstandard, Version=2.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51"/>
        ... 
      </assemblies> 
    </compilation> 
    <httpRuntime targetFramework="4.7.1" />
 <system.web>
```