# 10. Understanding the design system

### Colors and fonts

In your project directory, go to `Assets → Colors`, here you'll find the color assets that the app curently uses, e.g primary and secondary backgrounds, primary and secondary text and control text. All colours have a light and dark mode equivalent so the app automatically users the relevant colour without you having to add any logic!

Also in the project directory is a folder called `Design System`, which contains a further 3 folders: `Colors`, `Fonts` and `Components`.

The `Colors` and `Fonts` folder contain simple logic to define your design systems colors and fonts so they're easily selectable in code from anywhere in the app. 

For example, to set a color to `primaryBackground` you would simply set it to:

```other
VStack { ... }
  .background(Color.designSystem(.primaryControlBackground))
```

```other
Text("Hello")
  .font(.designSystem(.button1))
```

You can see a list of available colors and fonts in the `ColorName.swift` and `FontType.swift` files, respectively.

### Components

In the `Components` folder you'll find the `PrimaryButton.swift` and `SecondaryButton.swift` files. These are defined here and are reusable so you don't need create a new button and style it in every file that needs a button.

To display a Primary Button, simply add:

```other
PrimaryButton {  
  print("Primary button tapped")
} label: {  
  Text("Sign In with Email")  
}
```
