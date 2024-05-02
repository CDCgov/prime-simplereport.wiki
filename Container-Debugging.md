At times, on-call personnel may be presented with a situation in which they need to quickly access container or application crash logs. Azure does not make this an intuitive process.

Thankfully, Azure does provide a centralized location for this information..._if_ you know where to look!

## Step 1: Navigate to the App Service
Most of our diagnostic tools will be specific to the App Service, unless you need direct DB logs. Even in that case, it is recommended to consult the App Service Logs before you proceed further, just to corroborate the symptoms you are seeing.

## Step 2: Find the "Diagnose and Solve Problems" Blade
Sidebar menu items in Azure are affectionately known as "blades". (This may be a reference to Microsoft's fascination with sharp objects, given the "Razor" framework, "C-Sharp", etc...or, it may be a reference to the concept of blade servers. You be the judge.) To proceed, find and select the blade for "Diagnose and Solve Problems", as shown:

![Screen Shot 2022-07-18 at 5 35 29 PM](https://user-images.githubusercontent.com/93527746/179629397-4d1fb4e4-5928-460a-9ed7-889f2e83a1d5.png)

## Step 3: Select the "Availability and Performance" Troubleshooting Category
We have several options to choose from. For most purposes, including container crashes, "Availability and Performance" is the best place to begin.

The correct option is highlighted below:

![Screen Shot 2022-07-18 at 5 35 47 PM](https://user-images.githubusercontent.com/93527746/179629582-49a586c8-a0cd-4112-b319-241675bea0d9.png)

## Step 4: Choose Your Tool
You will be presented with a collection of tool blades along the left sidebar. "Container Issues" keeps a record of recent container crashes, and is a great place to see, at-a-glance, what may be causing the problem.

# Deployment Debugging
If you run into continued deployment failures for an environment, use the above process on the `staging` slot's App Service. The "Container Crash" blade will indicate exactly why a container is failing to start.