As of version 3.0.13 you can now use LocalizationKit in Objective C projects.

```objectivec
@import LocalizationKit;

// Starting the service
[Localization startWithAppKey:@"407f3581-648e-4099-b761-e94136a6628d" live:true];


// Getting available languages
[Localization availableLanguages:^(NSArray<Language *> * _Nonnull languages) {
    NSLog(@"Languages");
}];

// Getting a localized string
NSString *helloWorldStr = [Localization get:@"Hello.Label" alternate:@"Hello World"];
```