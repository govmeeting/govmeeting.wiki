# How it Works

If  transcripts already exist of government meetings, the software will automatically use those. Otherwise, we will use crowd-sourcing to create  transcripts from recordings. A database will be created from this information, which the  public will access in various ways.

Why not just download the minutes of meetings and use that – instead of transcribing everything that was said?
* Meeting minutes are normally missing a lot of detail.
* Most of the individual opinions expressed at meetings are often missing.
* Often the report of what was said is “sanitized”  by those who don’t want their decisions challenged.

## Volunteer System
There will be a volunteer system where people can donate a few minutes of their time to help with the transcript.
* For existing transcripts, they will add tags and category names for the issues discussed.
* Otherwise, they will view and listen to a short segment of the meeting and transcribe what was said.
  The software will then put all the individual pieces together to form a complete transcript.

The way this system will normally operate is as follows:

### 1. Obtain transcripts
If transcripts of the meetings exist and can be obtained, they will be automatically converted into a format that the software can use. For example, PDF files will be converted into text files. If this is the case, we can skip the next two steps and proceed to "Tagging" below.

### 2. Obtain recordings
* In some instances, downloadable recordings of public meetings are available. In this case the software will automatically do the downloads.
* Sometimes meetings are broadcast on public access TV. It may be possible for a volunteer to obtain a copy of the digital recording from the station. Or it may be necessary for someone to connect their TV and computer and use software to capture the recording digitally.
* If neither are possible, a volunteer would need to personally attend the meeting and record it with a portable device.

### 3. Create transcripts
This is where crowd-sourcing is of great value. It is unreasonable to expect a single person or even a few dedicated people to do this time-consuming work. The software will split the recording into manageable pieces of perhaps ten minutes each.
Let's assume meetings are two hours long and it takes 20 minutes to transcribe a 10 minute segment. In this case, 12 people can complete the task, donating 20 minutes each. It is not unreasonable to think we can't find 12 volunteers to give 20 minutes each in a city of 50,000 people.

### 4. Tagging
Again crowd sourcing would be used. The transcripts need to be tagged by topic and speaker. Each time the speaker or the topic changes, a tag needs to be added to the transcript. The software would include features to facilitate this process. The volunteers will be able to select from a list of possible speakers and topic names. It is estimated that 6 volunteers could do the task, by donating about 20 minutes each.

### 5. Error detection
Various methods will be built into the software to detect either accidental or deliberate invalid data. For example: The transcriptions will be reviewable by others. There can be overlaps in the time segments where the transcripts can be compared. People will most likely need to register prior to doing crowd-sourcing work. Users will be able to vote on the accuracy of others’ work.

## Public System
There will be a general public system where people access this information. For example:
* They can see what each government official  said on a specific topic.
* They can sign up for alerts, via email or text messages, when specific topics are discussed.

The way this system will normally operate is as follows:

### 1. Update database
Completed transcripts will be pulled from the Volunteer system. Database tables will be automatically updated from the information they contain. It will allow the information to be searchable in many ways — by meeting type, date, speakers, topics, etc.

### 2. Front-end App
* Access information through direct searching or browsing.
* Receive alerts via email, text messages or on a smart phone app.
* Display various reports summarizing by topic, elected representative or both.
* Use an API (application programming interface) to allow access from other software programs.

## Why Two Systems

At the top-most level, the design consists two distinct systems

* Volunteer Site - that used by community volunteers to create the data
* Public Site - that used by the public to access the data

Technically, both could be merged into one. But the design is much cleaner if they are kept separate.

### 1. Differ in function
* The public website will be used by a large number of people. It will not require a sign-in to browse or search the data. It will use a simple sign-up for alerts. The application would perform better if  most of the processing is done within the browser. The server will send JSON data to a single-page type app in a browser or smartphone.
* The volunteer site will be used by a smaller number of people. It needs strong membership and role capabilities. It involves video processing. Much of the membership functions and video processing can be done on the server side.

### 2. Greater flexibility
* It splits the complexity in half. This make the entire project twice as manageable.
* Two groups of developers can work in parallel on the final solution.
* The two halves can be built using separate technologies, allowing more skills to be harnessed. 
* Porting the software to other server and database technologies is made much simpler.

### 3. Simple Interface
* Transcript files from the volunteer site become the input to the public system.
* The directory containing these files will be monitored for changes. New and updated files will be processed by the public website and its database updated. This may involve just polling for changes once per day.

# Public System Design

For an overview of the Public System features, click the "Overview" tab above. To return here, click the "Wiki" tab.

This system will consist of the following components:

* A meeting database that is built from the text files that contain the transcripts and other information on the meetings.
* A web service which will provide JSON data to its clients using a RESTful API. (Representational state transfer)
* A browser client running a single-page style application (SPA), which requests data from the server using the RESTful API.
* A data update process running on the server which will poll the volunteer site for new or updated meeting transcript files.

## Database Design

This database will store the transcripts of the meetings, plus other information related to the meetings, such as name of government entity, time, place and participants. It will also contain the speaker and topic tags that were added by the volunteers.

This database should be separate from the CMS database. Combining the two would immensely complicate things. It would be much more difficult to switch databases and/or CMS's in the future.

To capture this information in a simple relational database, we could use the following tables and included fields.

### "Government Entity" table

Field	| Meaning	| Example-1	| Example-2	| Example-3
------------- | ------------- | ------------- | ------------- | -----------
PrimaryKey | unique key | 1 | 2	| 3
Name | name of entity | Senate | Assembly | Planning Board |
Country | country location |U.S.A | U.S.A	| U.S.A |
State | state location | | Iowa	| New Jersey |
County | county or region location | | | Gloucester |
Municipal | city or town | | | Monroe Township |

*More examples for Government Entity table

Field | Example-4 | Example-5
--- | --- | ---
PrimaryKey | 4 | 5
Name |	Vidhan Sabha | Municipal Council
Country | India | India
State | Andhra Pradesh	| Andhra Pradesh
County	| | Kadapa district | 
Municipal | | Rayachoty | 

Note that if the government entity is at the national level, its state, county and municipal locations are null. If the entity is at the state level, its county & municipal locations are null, etc.

I need to expand these example for other countries. If you are reading this and have other examples, or reasons why this will not work for some countries, please add comments below.

### "Meeting" table

Field | Meaning | Example-1 | Example-2
--- | --- | --- | ---
PrimaryKey | unique key | 1 | 2
GovEntity | key to government entity | 2 (U.S Senate) | 4 (Vidhan Sabha)
Time | meeting time | Aug 3, '14 19:30 | May 2, '14 13:00
Text | transcription text | "The meeting will come to order. ..." | "The assembly will convene. ..."

The speakers at the meetings could be representatives of the governing entity or of the general public. In either case, there can be the same people attending meetings in more than one government entity. We will want to track  what the same representative says across each of the bodies of which he/she is a member. Therefore we need a unique identifier for each representative.

We will need to decide on what information is required for this identification. We obviously won't have a person's national identity number of something of that nature. We may need to use a combination of more than one field to identify someone. For example, address and name.

There will be a "Representative" table which contains a unique personal identifier for each representative.

### "Representative" table

Field | Meaning | Example-1 | Example-2
--- | --- | --- | ---
PrimaryKey | unique key | 1 | 2
FullName | full name | Rep. Steve Jones | Chairman Ravi Anand
Identifier | personal identifier | (to be decided | (to be decided)

There will also be a table, "RepresentativeToEntity", which links representatives and the government entities on which they serve. Note that the same representative can serve on multiple government entities.

### "RepresentativeToEntity" table

Field | Meaning | Example-1 | Example-2 | Example-3
--- | --- | --- | --- | ---
Representative | key to representative | 1 | 2 | 2
GovEntity | key to government entity |  5 |  7 |  9

There will be a "Citizen" table for members of the public. The Citizen table will contain a foreign-key pointing to the meeting at which this person spoke.

We do not want track what members of the public say across all the meetings that they attend. That is too Orwellian to consider. Therefore the name that the person gives when they speak at a meeting is all that we need to identify that person at that particular meeting. We do not need to correlate that name across meetings. We may even prefer to just store first name and last initial, so that we do not have the ability to track people even if we wanted to.

### "Citizen" table

Field | Meaning | Example-1 | Example-2
--- | --- | --- | ---
PrimaryKey | unique key | 1 | 2
Name | name | John J. | Rai S.
Meeting | key to meeting | 2 (U.S Senate meeting on Aug 3 '14) | 4 (Vidhan Sabha meeting on May 2 '14)

Each government entity (for example the U.S. senate or the Zoning Board in Monroe Township, NJ, USA) will have its own unique names for categories and topics discussed at their meetings. Therefore, the Tag Name table contains a foreign-key pointing to the government entity.

### "Topic" table

Field | Meaning | Example-1 | Example-2
--- | --- | --- | ---
PrimaryKey | unique key | 1 | 2
GovEntity | key to government entity | 2 (U.S Senate) | 2 (U.S Senate) | 4 (Vidhan Sabha)
Type | Category or Topic | Category | Topic | Category
Name | topic name | Health | Obamacare | education

The full transcript of the meeting is a string of text. The Speaker Location and Tag Location tables contain pointers into the text, namely the start and end points at which either the speaker or the tag changes. These will be character pointers into the text string.

### "Speaker Tags" table

Field | Meaning | Example-1 | Example-2
--- | --- | --- | ---
PimaryKey | unique key | 1 | 2
Speaker | key to speaker | 1 (Rep. Jones) | 2 (Chair. Anand)
Meeting | key to meeting | 1 (meeting #1) | 2 (meeting #2)
Start | point when speaker starts talking | 521 | 12045
End | point when speaker stops talking | 1050 | 14330

### "Topic Tags" table

Field | Meaning | Example-1 | Example-2
--- | --- | --- | ---
PrimaryKey | unique key | 1 | 2
Tag | key of tag | 1 (energy) | 2 (education)
Meeting | key to meeting | 1 (meeting #1) | 2 (meeting #2)
Start | point when topic starts | 750 | 14500
End | point when topic stops | 1345 | 17765

The size of the final meeting database is very small. Let's assume a transcript of 20,000 words and average word size of 6 characters (the average for English). An entire year of monthly town council meetings can fit into 1.5 meg of storage. This is a trivial amount of data for today's computers or smart phones. This will enable us to build applications where much of the data is be stored locally on a user's computer or smartphone -- for high performance and the ability to run the application off-line.

## Web Service

The web service will provide a RESTful API. It will allow the following calls to be made by the clients.  This API list will change and grow as requirements become clearer.

[ By "entity" below, is meant a specific government entity - for example: Planning Board, Monroe Township, Gloucester County, New Jersey, U.S.A.]
[ By "rep", is meant a representative of the entity who serves on the board or assembly - for example: Senator John Jones]

* Get all data for an entity.
* Get list of meetings for an entity.
* Get all data for a meeting.
* Get all reps for an entity.
* Get all data for a rep.
* Get all data for a rep at a meeting.
* Get all topics for an entity.
* Get all data for a topic.
* Get all topics at a meeting.
* Get all topics for a rep at a meeting.
* Get all data for a rep on a topic

The web service will be built using Asp.Net WebApi. WebApi is an open-source project started by Microsoft for building RESTful services. The service can run either in IIS or in a self-hosted stand-alone process.

On the page for "Asp.Net WebApi,":http://www.asp.net/web-api there is also a link for downloading the latest Visual Studio Express, a free version of Visual Studio that can be used for building the service.

We will use Entity Framework for object to relational database mapping.

## Browser Client

The browser client will be designed as a "single-page application (SPA).":http://en.wikipedia.org/wiki/Single-page_application A “single-page” app isn’t necessarily always literally “one page”. We may want to employ a few completely unique main page templates – for example one for browsing the data, one for signing up for alerts, etc.

But each page template is retrieved just once on a single page load and then various sections of the page are re-configured by retrieving the appropriate resource or data from the server, without re-loading the page.

We will use Javascript and "AngularJS.":http://angularjs.org/ (also see: "Wikipedia article.":http://en.wikipedia.org/wiki/AngularJS ) AngularJS is an open-source web application framework, maintained by Google and the community, that assists with creating single-page applications. It has many features that make it easier to create SPAs and simplify the markup.

## Data Update

A data update process will poll the volunteer site for new or updated meeting transcript files. This may be run once per day during a time when the web server is least loaded. The web server will probably be taken offline momentarily while the new data will be imported into the database.

This process will use a simple directory sync to pull new and updated files from the transcribers web site.