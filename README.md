# Vertical Slice Architecture

[![C#](https://img.shields.io/badge/C%23-C%23-512BD4?style=flat-square)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/overview)
[![Blazor Web App](https://img.shields.io/badge/Blazor-Web%20App-512BD4?logo=blazor&logoColor=white)](https://learn.microsoft.com/en-us/aspnet/core/blazor/?view=aspnetcore-10.0)
[![Interactive Server](https://img.shields.io/badge/Render%20mode-Interactive%20Server-512BD4)](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes?view=aspnetcore-10.0)

In this project, I decided to cover another architectural pattern: the **Vertical Slice Architecture**, created in 2018 by Jimmy Bogard.

**The starting point:** I was working in Blazor and noticed how many dependencies a Blazor project naturally demands; as a junior dev, it was quite hard to grasp each element's business logic ownership.
So I tried to think about how I could make onboarding into the project easier for myself, as if I were asked to redesign it.

I created a new Blazor Web App project in Visual Studio, and then I hit a wall: how do I organize the project's directories and files?

First, it helps to study what a vertical slice architecture actually is; then, once you've vaguely grasped it, you start wondering how to distribute files and directories.
One objection that came to mind when I first read about vertical slice architecture is the MainLayer. The MainLayer is common ground for every vertical slice, is shared between each slice, and then you think about the spinner, and routes, and imports... many elements must be shared, so you cannot start creating n separate files and call it a day; you've got to ask yourself **what is shared and why.**

## Defining purposes and roles of each file and directory
Here I describe the role of each element and pick candidates for shared features and low-coupling features.
