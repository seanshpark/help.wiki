MSBuild tips

## Show some message for debugging
```
  <Target Name="ShowMsg">
    <Message Text="SomeName = $(SomeVar) "/>
  </Target>
```
