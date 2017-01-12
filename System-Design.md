# Overview

The Front-end is written in Typescript using Angular 2. We are using Minko Gechev's angular-seed project at [mgechev/angular-seed](https://github.com/mgechev/angular-seed) as a starting code base for the Angular 2 projects. This allows us to start off with many nice features for tooling, testing, debugging, best coding practices, i18n support and deployment, including Docker support.

The Typescript/Angular2 projects are set up to be independent on any of the C# projects during development. Most of the Typescript/Angular code so far has been developed using Visual Studio Code. But it should be possible to develop the Typescript/Angular code using any IDE or even smart text editor of one's choice.

Most of the C#/Asp.Net code was developed in Visual Studio 2015. But it is possible to develop this code on other platforms, like Mac OS and Linux. We are using .NET Core, which is both open-source and cross platform.
[DotNet Core](https://github.com/dotnet/core)  [Asp.Net Core](https://github.com/aspnet/home)

# Quickstart

Fork the repo and clone it locally.

## Run BrowserApp and WebApp in Visual Studio

    Open govmeeting.sln in Visual Studio.
    Set Server/WebApp as the startup project and start Debug.

In Task Runner Explorer, the "Open Project" event for BrowserApp is bound to the "build.dev.watch" task. Any change to a source file in BrowserApp will trigger a build of this project and immediately display the changes in the browser.
This will require you to have installed "yarn" globally. Yarn is a replacement for npm. See: [Install Yarn](https://yarnpkg.com/en/docs/install)

## Run only BrowserApp

This will use static files as input instead of calling the WebApp.

    cd src/Client/BrowserApp
    npm install
    npm start

## Develop BrowserApp in VSCode

    Run the steps above for building and running BrowserApp
    Open the src/Client/BrowserApp folder in Visual Studio Code.

## Generate BrowserApp docs

    npm run compodoc
    npm run serve.compodoc

## Run BrowserApp tests

    npm test  

or to run test continually on every change:  
 
    npm text.watch    

# Folder Structure

```
.
├── Data                       <- files for testing
├── ExternalLibraries          <- external libraries (except Nuget) 
├── images                     <- image files
├── packages                   <- Nuget packages
└── src                        <- source code of the application
    └── Backend                    <- Backend processing of transcripts
    |   └── PreProcessTranscripts
    |         ├── ProcessAllTranscripts  <- Process all transcripts
    |         ├── ProcessTranscript      <- Process a transcript PDF file
    |         └── testdata               <- test input
    ├── Client                     <- Frontend
    |    ├── BrowserApp             <- Typescript/Angular app
    |    │    ├── src                <- source for our application
    |    │    |  |  Note that folders other that 'src' are for angular-seed.
    |    |    |  |  See Readme.md in this folder for their description.
    |    |    |  └── client
    |    |    |    ├── app
    |    |    |    |   ├── about     <- About page
    |    |    |    |   ├── addtags   <- Feature for a volunteer to add tags to transcript
    |    |    |    |   ├── home      <- (This is the sample home page from angular-seed.)
    |    |    |    |   ├── homepage  <- Our homepage
    |    |    |    |   ├── meeting   <- Feature for a user to view a transcript
    |    |    |    |   ├── shared    <- shared services, directives and components
    |    |    |    ├── assets        <- data files, images
    |    |    |    └── css           <- css files
    |    |    └── e2e                <- end-to-end tests
    |    ├── BrowserAppTest          <- Jasmine tests (to be replaced with angular-seed test framework.)
    ├── Database             <- Database access
    |    ├── DbAccess                <- Class library project for database access
    |    ├── DbAccessTests           <- NUnint tests of DbAccess
    |    ├── Documentation           <- Sandcastle project to generate docs
    |    ├── LoadTranscriptIntoDb    <- load a transcript text file into database (Calls ReadTranscript)
    |    ├── LoadTranscriptIntoDb_Tests   <- NUnit tests of LoadTranscriptIntoDb
    |    ├── Model                   <- Code-first C# model classes for E.F.
    |    ├── ReadTranscript          <- Parse a transcript text file
    |    ├── ReadTranscript_Tests    <- NUnit tests of ReadTranscript
    ├── Server             <- Web Server
    |    ├── Data                <- DbContext & Migrations
    |    ├── Features            <- (We organize our code by feature.)
    |    │    ├── Account            <- Handle Register & Login
    |    │    ├── Addtags            <- Feature for a volunteer to add tags to transcript
    |    │    ├── Admin              <- Administer users and user claims
    |    │    ├── Home               <- Out home page
    |    │    ├── Manage             <- Users management of their accounts
    |    │    ├── Meetings           <- Feature for a user to view a transcript
    |    │    ├── Shared             <- partial page layouts and other shared 
    |    │    ├── Transcripts        <- Transcript repository
    |    ├── Properties              <- launch settings
    |    ├── Services                <- our shared services
    |    ├── StartupCustomizations   <- (Here we specify our use of Features.)
    |    ├── wwwroot                 <- static content

```