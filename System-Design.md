# Overview

The Front-end is written in Typescript using Angular 2. We are using Minko Gechev's angular-seed project at [mgechev/angular-seed](https://github.com/mgechev/angular-seed) as a starting code base for the Angular 2 projects. This allows us to start off with many nice features for tooling, testing, debugging, best coding practices, i18n support and deployment, including Docker support.

The Typescript/Angular2 projects are set up to be independent on any of the C# projects during development. Most of the Typescript/Angular code so far has been developed using Visual Studio Code. But it should be possible to develop the Typescript/Angular code using any IDE or even smart text editor of one's choice.

Most of the C#/Asp.Net code was developed in Visual Studio 2015. But it is possible to develop this code on other platforms, like Mac OS and Linux. We are using .NET Core, which is both open-source and cross platform.
[DotNet Core](https://github.com/dotnet/core)  [Asp.Net Core](https://github.com/aspnet/home)

# Quickstart

Fork the repo and clone it locally.

We can run the BrowserApp (Typescript/Angular) standalone. It then uses static test files instead retrieving the data via the Web API from the Asp.Net server app. This has the advantages of:

* Speeding up debugging
* Allows using other IDE or text editors for development.

### BrowserApp - Typescript/Angular

Install the latest nodejs and start a command shell.

    cd src/Client/BrowserApp
    npm install
    npm start

We can open the src/Client/BrowserApp folder in Visual Studio Code or another IDE.

### WebApp - C#/Asp.Net

First build the BrowserApp as above.
Open the govmeeting.sln file in Visual Studio.
Set Server/WebApp as the startup project.

There may currently be a problem with loading the solution file directly after cloning the project. The last time I tried it, I needed to first restore some dependencies which VS didn't do on it's own.

The client app needs to be built first. The Task Runner in Visual Studio is not currently set up to do this. That is why we first build the BrowserApp from the command line, as described above.

Note also that currently when the BrowserApp is being served by the WebApp, we see two navigation bars at the top of the screen. This needs to be fixed.