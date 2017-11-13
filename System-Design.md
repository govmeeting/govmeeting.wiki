# This System Design documentation is currently outdated. 

A change was made to use angular-cli instead of angular-seed and it is currently being migrated to use aspnet/JavaScriptServices.




# Overview

The Front-end is written in Typescript using Angular 2. We are using Minko Gechev's angular-seed project at [mgechev/angular-seed](https://github.com/mgechev/angular-seed) as a starting code base for the Angular 2 projects. This brings in many nice features for tooling, testing, debugging, documentation, best coding practices, i18n support and deployment (including with Docker).

The Typescript/Angular2 projects can be developed independent of the C# projects. Most of the Typescript/Angular code so far was developed using Visual Studio Code. But it should be possible to develop the Typescript/Angular code using any IDE or smart text editor of one's choice.

Most of the C#/Asp.Net code was developed in Visual Studio 2015. But it is possible to develop this code on other platforms, like Mac OS and Linux. We are using .NET Core, which is both open-source and cross platform. See: 
[DotNet Core](https://github.com/dotnet/core)  and [Asp.Net Core](https://github.com/aspnet/home)

# Quickstart

Fork the repo and clone it locally.

## Develop all projects in Visual Studio

Install [Node.js](https://nodejs.org)  
Install [Yarn](https://yarnpkg.com/en/docs/install) (needed for BrowserApp build)  
Open govmeeting.sln solution file  
Set Server/WebApp as the startup project.  

## Develop Front-end only

When run standalone without the Asp.Net server, it will use static test files as input.

Install [Node.js](https://nodejs.org)

    cd src/Client/BrowserApp
    npm install
    npm start

Open the "src/Client/BrowserApp" folder in Visual Studio Code or any other IDE or file editor.    

# Folder Structure

```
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
    |    |    |    |   ├── addtags   <- Feature for adding tags to transcript
    |    |    |    |   ├── fixasr    <- Feature for fixing auto speech recognition text
    |    |    |    |   ├── home      <- (This is the sample home page from angular-seed.)
    |    |    |    |   ├── homepage  <- Our homepage
    |    |    |    |   ├── meeting   <- Feature for viewing  a transcript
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
    |    │    ├── Addtags            <- Server API for adding tags to transcript
    |    │    ├── Fixasr             <- Server API for fixing auto speech recognition text
    |    │    ├── Admin              <- Administer users and user claims
    |    │    ├── Home               <- Home page
    |    │    ├── Manage             <- Users management of their accounts
    |    │    ├── Meetings           <- Server API for viewing meeting transcript
    |    │    └── Shared             <- partial page layouts and other shared 
    |    ├── Properties              <- launch settings
    |    ├── Services                <- our shared services
    |    ├── StartupCustomizations   <- (Here we specify our use of Features.)
    |    └── wwwroot                 <- static content
```