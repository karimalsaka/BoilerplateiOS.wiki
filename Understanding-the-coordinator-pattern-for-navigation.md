1. # **How to add screens to an existing flow coordinator**

Let's say we wanna add a new screen to PDP that is shown when a user taps a product on the home screen.

We'll go to the `HomeFlowRouter.swift` and add a new case to the `HomeFlowRouter` enum - let's call it `pdp`.

*Xcode will now prompt you to update the switch statemets in this file to accomodate for the new case. Youll need to update the following*

1. Update the switch statement within `var title: String { ... }` to return your chosen title for the new screen
2. Update the switch statement within `var transition: NavigationTranisitionStyle { ... }` to return your chosen transition for how this screen should be shown

   The different transition styles are:
> *   .presentModally* - presents the view as a modal
> *   .presentFullscreen* - presents the view as a full screen modal
> *   .push* - pushed the view onto the navigation stack 
> *   .pushWithoutBackOption* - pushes the view onto the navigation stack but while hiding the navigation bar in the destination view

3. Update the switch statement within `func view() -> some View { ... }` to return declare your SwiftUI view file for this screen

And it's that simple. To test this works, go to the home screen and create a button with the action: `coordinator.show(.pdp)`. Now run the app, tap that button, and you're screen should appear as expected!

2. # How to create a new flow

## Creating a new flow coordinator

*Ps. This will likely be a pre-requisitre if you wanna add a new tab to the tab bar.*

Let's say you wanna create a new flow for your dashboard flow. The first thing you'll need to do is create a new router that conforms to the NavigationRouter protocol:

Into a new swift file, copy the following template:

```other
import SwiftUI

enum DashboardFlowRouter: NavigationRouter, Equatable {
    case dashboardLanding
    
    var title: String {
        switch self {
        case .dashboardLanding:
            return "Dashboard"
        }
    }

    var transition: NavigationTranisitionStyle {
        switch self {
        case .dashboardLanding:
            return .push
        }
    }
    
    @MainActor @ViewBuilder
    func view() -> some View {
        switch self {
        case .dashboardLanding:
            // your SwiftUI dashboard view
            DashboardView()
        }
    }
}
```

Update the names to match your use case and add more screens as required. Once that's completed, we'll need to create a flow coordinator, so in a new file, pase and adjust the following template as required:

```other
import Foundation
import SwiftUI

class DashboardFlowCoordinator<Router: NavigationRouter>: Coordinator<DashboardFlowRouter> {
    // this is an optional property, in case you need a reference to the tabbar (parent) coordinator
    private var tabbarCoordinator: TabBarCoordinator<TabBarRouter>?
    
    init(navigationController: UINavigationController = .init(), startingRoute: DashboardFlowRouter? = nil, tabbarCoordinator: Coordinator<TabBarRouter>? = nil) {
        self.tabbarCoordinator = tabbarCoordinator as? TabBarCoordinator<TabBarRouter>
        super.init(navigationController: navigationController, startingRoute: startingRoute)
    }

    // Override the base Coordinator's show() function because the environmentObject needs to be of type DashboardFlowCoordinator and not BaseCoordinator
    public override func show(_ route: DashboardFlowRouter, hideTabBar: Bool = false, hideNavBar: Bool = false, animated: Bool = true, environmentObjects: [any ObservableObject] = []) {
        var environmentObjects: [any ObservableObject] = environmentObjects
        environmentObjects.append(self)
        super.show(route, hideTabBar: hideTabBar, animated: animated, environmentObjects: environmentObjects)
    }
}
```

This is all you need to get up and running, however you can add more properties and functions to this coordinator as your use case requires. You can also update the `init` function to accept the parameters that you require. Check out `AuthenticationFlowCoordinator.swift` for an example of adding addition parameters and functions to the coordinator.

## **Adding the new flow as a new tab in the tab bar**

Now we need to add a new tab for the dashboard to our Tab bar. This is very simple.

1. Now let's add a Dashboard tab to the TabBarRouter

In `TabBarRouter.swift`, you'll see we currenlt have two cases in the enum: `home` and `settings`, representing our two existing tabs. The first step to adding a new tab is to add a new case to the enum, perhaps `case dashboard`.

Next you'll need to update the switch statement within `var title: String { ... }` and `var imageName: String { ... }` to declare the title and image asset name to be used for this tab.

2. In `TabbarCoordinator.swift`, Xcode will prompt you to update the switch statement on `line 56` to include the new tab you added in step one

Here you just need to initialse your coordinator and call it's `start()` function. Continuing with our dashboard example, the block should be as follows:

```other
case .dashboard:
            let coordinator = DashboardFlowCoordinator<DashboardFlowRouter>(
                navigationController: navController,
                startingRoute: .dashboard, // the screen the coordinator will land on when the .start() is called, this is optional if you don't want to have a default screen. If this is nil, you'll need to call coordinator.show() after coordinator.start() to present your first screen
                tabbarCoordinator: self // passing a refererence of the parent coordinator if we need to, otherwise could remove this line
            )
            coordinator.start()
```

Now run the app and Voila! you should see you tab in the tabbar!

---
[Previous: Connecting RevenueCat to your App](Connecting-RevenueCat-to-your-App)
