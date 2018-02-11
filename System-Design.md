# Overview

The Front-end is written in Typescript using Angular (2+).
The web server and backend are in C# and  [DotNet Core](https://github.com/dotnet/core)  and [Asp.Net Core](https://github.com/aspnet/home)

The Typescript/Angular2 projects can be developed independent of the C# projects, using any IDE or smart text editor of one's choice.


# Folder Structure

```
├── ExternalLibraries          <- external libraries (except Nuget)
├── images                     <- image files
├── packages                   <- Nuget packages
└── src                        <- source code of the application
    └── Backend                    <- Batch backend server processes
    |   ├── ProcessIncoming           <- Process incoming raw transctipt and recording files
    |   ├── ProcessRecordingLib       <- process recordings
    |   ├── ProcessTranscriptLib      <- process transcripts
    |   ├── Shared                    <- shared processing
    |   └── SpecificTranscriptFixes   <- processing specific to a single government's transcripts
    ├── Database             <- Database access
    |    ├── DbAccess                <- Class library project for database access
    |    ├── DbAccessTests           <- NUnint tests of DbAccess
    |    ├── Documentation           <- Sandcastle project to generate docs
    |    ├── LoadTranscriptIntoDb    <- load a transcript text file into database
    |    ├── LoadTranscriptIntoDb_Tests   <- NUnit tests of LoadTranscriptIntoDb
    |    ├── Model                   <- Code-first C# model classes for E.F.
    |    ├── ReadTranscript          <- Parse a transcript text file
    |    ├── ReadTranscript_Tests    <- NUnit tests of ReadTranscript
    ├── Client             <- (not used) Previously Server/ClientApp code was here.
    ├── Server             <- Web Server
    |	 ├── ClientApp          <- Angular Frontend App
    |    |    ├── app			  <- source
    |    |    |   ├── about     	<- About page
    |    |    |   ├── addtags   	<- Feature for adding tags to transcript
    |    |    |   ├── app-routing   <- routing module
    |    |    |   ├── fixasr    	<- Feature for fixing auto speech recognition text
    |    |    |   ├── home      	<- Homepage
    |    |    |   ├── meeting   	<- Feature for viewing  a transcript
    |    |    |   ├── navmenu   	<- Navigation menu
    |    |    |   ├── shared    	<- shared services, directives and components
    |    |    |   ├── test		   	<- test module that comes with Angular release
    |    |    |   ├── temppages		<- pages used only during development
    |    |    |   ├── video         <- show a video
    |    |    |	  └── volunteer     <- volunteer collaboration page
    |    |    ├── dist           <- compiled, minified distribution files
    |    |    └── test           <- code tests
    |    |    └── e2e            <- end-to-end tests
    |    ├── Data              <- DbContext & Migrations
    |    ├── Features          <- (We organize asp.net code by feature.)
    |    │    ├── Account            <- Handle Register & Login
    |    │    ├── Addtags            <- Server API for adding tags to transcript
    |    │    ├── Fixasr             <- Server API for fixing auto speech recognition text
    |    │    ├── Admin              <- Administer users and user claims
    |    │    ├── Home               <- Home page
    |    │    ├── Manage             <- Users management of their accounts
    |    │    ├── Meetings           <- Server API for viewing meeting transcript
    |    │    ├── Shared             <- partial page layouts and other shared code
    |    │    └── Video              <- controller for serving videos
    |    ├── node_modules            <- ClientApp node modules
    |    ├── Properties              <- launch settings
    |    ├── Services                <- our shared services
    |    ├── StartupCustomizations   <- (Here we specify our use of Features.)
    |    └── wwwroot                 <- static content
    ├── testdata           <- test data
    └── Utilities          <- utilities
```