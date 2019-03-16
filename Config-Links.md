#Android
settings.gradle
`include ':react-native-gesture-handler'
project(':react-native-gesture-handler').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-gesture-handler/android')` 

build.gradle
`dependencies {
    implementation project(':react-native-gesture-handler')
}`

MainApplication
```implementation project(':react-native-gesture-handler')```

    @Override
    protected List<ReactPackage> getPackages() {
      return Arrays.<ReactPackage>asList(
          new MainReactPackage(),
            new RNGestureHandlerPackage()
      );
    }