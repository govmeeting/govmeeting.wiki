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

This system will consist of the following components:

* A meeting database that is built from the text files that contain the transcripts and other information on the meetings.
* A web service which will provide JSON data to its clients using a RESTful API. (Representational state transfer)
* A browser client running a single-page style application (SPA), which requests data from the server using the RESTful API.
* A data update process running on the server which will poll the volunteer site for new or updated meeting transcript files.

## Database

This database will store the transcripts of the meetings, plus other information related to the meetings, such as name of government entity, time, place and participants. It will also contain the speaker and topic tags that were added by the volunteers.

This database will be separate from the CMS database. Combining the two would greatly complicate things. It would be much more difficult to switch databases and/or CMS's in the future.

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

There will be no unique identifying key for citizens. We do not want nor need to track members of the public across all the meetings that they attend. That is a bit Orwellian to consider.

We just need to identify each speaker within the context of a single meeting. We could use their first name + last initial.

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

[ A specific government body would be, for example: Planning Board, Monroe Township, Gloucester County, New Jersey, U.S.A.]
[ By "rep", is meant a representative of the entity who serves on the board or assembly - for example: Senator John Jones]

* Get all data for an government body .
* Get list of meetings for an government body .
* Get all data for a meeting.
* Get all reps for an government body .
* Get all data for a rep.
* Get all data for a rep at a meeting.
* Get all topics for an government body .
* Get all data for a topic.
* Get all topics at a meeting.
* Get all topics for a rep at a meeting.
* Get all data for a rep on a topic

There are tools for automatically generating a WebApi from database tables that can help in the development.

## Browser Client

The browser client will be designed as a [single-page application (SPA).](http://en.wikipedia.org/wiki/Single-page_application) A “single-page” app isn’t necessarily always literally “one page”. We may want to employ a few completely unique main page templates – for example one for browsing the data, one for signing up for alerts, etc.

But each page template is retrieved just once on a single page load and then various sections of the page are re-configured by retrieving the appropriate resource or data from the server, without re-loading the page.

We will use Javascript and [AngularJS.](http://angularjs.org/) AngularJS is an open-source web application framework, maintained by Google and the community, that assists with creating single-page applications. It has many features that make it easier to create SPAs and simplify the markup.

## Data Update

A data update process will poll the volunteer site for new or updated meeting transcript files. This may be run once per day during a time when the web server is least loaded. The web server will probably be taken offline momentarily while the new data will be imported into the database.

This process will use a simple directory sync to pull new and updated files from the transcribers web site.

# Volunteer System Design

Volunteers use this system to work together to produce the meeting data that the public will then access.  The primary volunteer effort will be to create the transcripts from the meeting videos. This system will consist of the following sub-components:

* Content Management System (CMS)*
* Video Processing
* Transcription
* Tag Transcripts*
* Workflow*
* Format existing transcripts*
* Phone App to Record Meetings*
* Media Storage*

## Content Management

We will make use of an existing off-the-shelf CMS. A CMS is used for creating and managing content created by multiple users. It should have the following features:

* Allow for user roles like Editor, Reviewer, etc.
* Excellent workflow support. 
* Good support for diverse content types including audio & video media
* Ease of integration with other components, like transcription tools and video processing libraries.
* Multilingual capability

There are many open source CMS's. In the Dot Net world there is Umbraco, Orchard and DotNetNuke. But those based on PHP seem to be much further developed. Specifically, I am referring to Drupal, Joomla and even WordPress with its latest improvements.

Of all of these, Drupal appears the best choice. Drupal provides one of the best development platforms for creating just about any kind of website. But the most important feature of Drupal is its community. The Drupal community is a force of nature. Joomla World Conference 2013 had 300+ attendees with 10 sessions. Wordcamp (for WordPress) Austin 2014 had 400+ attendees with 38 sessions. Drupalcon Austin 2014 had 3,500 attendees from 60 countries with 469 sessions!
[Wordcamp Austin 2014](http://2014.austin.wordcamp.org/schedule/) – [Joomla World Conference 2013 2014](http://lanyrd.com/2013/joomla-world-conference/schedule/) – [Drupalcon Austin 2014](https://austin2014.drupal.org/sessions/proposed)

Drupal has its issues. Primarily, its richness also means complexity and a steep learning curve. But its problems are being met head-on by a developer community of thousands. The new release, Drupal 8, which just came out addreses many of its problems.

Drupal is most supported on a “LAMP” stack (Linux, Apache, MySql and PHP). But it can be also run in Windows and Mac. And running it in a Docker container greatly simplfies installation issues.

Drupal is much more than a content management system. It has either built-in support or contributed modules for most of what we will be doing.

* It has rich features for memberships, user profiles and roles.
* “Organic Groups” is a module for organizing work groups with each working on their own content.
* It has strong multilingual support.
* There are modules for blogs, wikis and forums.
* There are even modules available for doing transcription, which we should be able to extend for our use.

## Video Processing

We need to build this component. It will be called from the CMS to split it up recorded video into the pieces that will be assigned to the crowd-sourcing volunteers. This many need to be an external process coded in a different programming language from the that used by the CMS. This will depend on the which software library provides the functionality that we need.

Below is a samplings of open-source libraries for audio/video processing. I have not looked into detail at each of them.

[Avisyth](http://avisynth.nl/index.php/Main_Page)
Avisyth is a powerful tool for video post-production. It provides ways of editing and processing videos. AviSynth works as a frameserver, providing instant editing without the need for temporary files.

[Avidemux](http://www.avidemux.org/)
Open-source program designed for multi-purpose video editing and processing.

[Kaltura](http://www.kaltura.org/)
The “Open Source Video Operating System” – Kaltura offers open source code but they also do paid video hosting. You can also download and install your own open source video hosting. There is an interface to Drupal and other CMSs. See the video [Drupal and Kaltura – Two Great Tastes That Taste Great Together](http://vimeo.com/29334043)

[librem](http://www.creytiv.com/rem.html)
Librem is a portable and generic library for real-time audio and video processing.

[FFMeg](http://www.ffmpeg.org/)
A complete, cross-platform solution to record, convert and stream audio and video. “FFMpeg is primarily a transcoder. It supports practically all audio/video codecs/containers as well as elementary stream formats in the market. It provides a host of audio filters (eg: resampling, downmix channels) and video filters (eg: crop, pad, etc) to use during transcoding.”

[Videoprocessing Project](http://videoprocessing.sourceforge.net/)
Video processing source code for algorithms and tools used in software media pipelines (e.g. image scalers, colour converters, etc.) The currently available source code is written in C++ with their associated libraries and DirectShow™ Filters. This project was originally started by developers at the Council for Scientific and Industrial Research (CSIR) in South Africa”

[VirtualDub](http://virtualdub.org/)
“A video capture/processing utility for 32-bit and 64-bit Windows platforms (98/ME/NT4/2000/XP/Vista/7), licensed under the GNU General Public License (GPL). It lacks the editing power of a general-purpose editor such as Adobe Premiere, but is streamlined for fast linear operations over video. It has batch-processing capabilities for processing large numbers of files and can be extended with third-party video filters. VirtualDub is mainly geared toward processing AVI files, although it can read (not write) MPEG-1 and also handle sets of BMP images.”

## Voice Recognition

If we can do some automatic transcription of the meeting, this could shorten the work of creating the final transcript. Human eyes would still need to look at the automatic transcription and verify and correct errors. But this could entail quite a bit less time than transcribing from scratch. 
 What voice recognition software is available for us to use? This could be mean software modules that we can make use of. Or it could mean a full application that we could interface to.

We have the advantage that we do not need to do real-time recognition. We can use more sophisticated algorithms that take longer to run. We can pre-process the audio files to improve the recognition rate. We can use multiple algorithms and merge the results.

Some of the options that we can look into are:

[Google Cloud Speech API](https://cloud.google.com/speech/)
The API recognizes over 80 languages and variants. It supports both real-time processing and transcription of audio files.

See also: [10 best transcription software to convert voice, audio, video to text](http://www.technonutty.com/2016/02/best-free-transcription-software.html)

## Transcription
 
This will provide a user interface for transcription of a video or audio recording.  The interface should be as intuitive and easy to use as possible. It will include basic media functions (play, pause, forward, reverse, etc.) It should be able to display an indicator within the transcribed text that shows the current corresponding position within the media. This will need to be developed as an extension or plug-in component of the CMS, so that it integrates well with the CMS user interface.

The functions that it will provide are:

* Provide a sign-up form for volunteers. Allow  users to choose to work only on transcribing meetings within own government entity or from elsewhere also.
* Display a list of recordings for which a transcription is required and allow the user to choose what they want to work on.
* Assign a segment of the recording to the user which still needs to be done.
* Display a  screen showing the video and a text area for typing the transcription.
* Provide basic media controls (play, pause, forward, reverse, etc.)
* Provide other aids to the user to help the transcription process (to be determined).

This component will need to be developed as an extension or plug-in component of the CMS, so that it integrates well with the CMS user interface.

The following are Drupal transcription modules which use crowd-sourcing. They are used for transcribing scanned books, documents and images. The don’t support video or audio but they implement the crowd-sourcing workflow procedures, which would be very similar to what we need.

[Scripto](http://scripto/)
Scripto is used by many libraries and some major national organizations for transcribing their historical documents. The Drupal module provides the minimum amount of features needed to run a Scripto application. But the editorial interface is implemented in a MediaWiki interface.

[Transcribr](http://www.drupal.org/node/1707036/)
The National Archives launched a Crowdsource Transcription website in January 2012. The site allowed the public to contribute to transcriptions of historical documents and help make them more accessible to the public. The pilot project is not currently available. The code was open-sourced as the Drupal Transcribr distribution.

The transcription of video and audio is very similar to a “close-captioning” function. The following are open source close-captioning programs, from which we may be able to make use of their code.

[Subtitle Edit](http://www.nikse.dk/subtitleedit/)
Subtitle Edit (also known as SE) “is a free and open-source subtitle editor to create, edit, adjust or synchronize subtitles for videos. The application has a very easy to use interface containing a list of existing subtitles, a wave form to visualize audio waves and a player which looks like Windows Media Player 11. It uses the VLC media player or DirectShow to play videos.”

[Aegisub](http://www.aegisub.org/)
“is a free, cross-platform open source tool for creating and modifying subtitles. Aegisub makes it quick and easy to time subtitles to audio, and features many powerful tools for styling them, including a built-in real-time video preview”

[Open Subtitle Edit](http://sourceforge.net/projects/opensubtitleed/)
“Provides an easy solution to various editing jobs such as translation, resyncing, adding and removing subtitles, as well as to creating subtitles for any video file from scratch. Requires .NET Framework 3.5 SP1, WMP.”

## Tag Transcripts

This means labelling each part of the meeting with the topic that was discussed. For example “Purchasing a new fire engine”, “Hiring of a town manager”, or “Main Street pavement repair”. This is something that can’t be done automatically by a computer. Someone needs to enter this information.

Software needs to be built to make this task as easy as possible. It could work as follows: The transcript is displayed in a scrollable window. The user clicks on any part of the transcript. A selection box opens showing all topics that currently exist for this government body. The user can select from the list. A tag is then added to the transcript that the place indicated is the start of discussion on this topic.

If the desired topic does not exist in the list, the user can enter a new topic.
There can be some options for filtering the list to existing topics from “within current meeting”, within past 6 months”, etc.

When the software is first released, we can probably get away with a couple of volunteers alternating this job for a few months. But eventually we will want to build a proper crowd-sourcing application. Anyone in the community would then be able to register as a volunteer. The transcript would be split into small segments. A few volunteers would work together and just need to donate few minutes each.
 
Before the transcript is read into the database, the topic names would be reviewed by a coordinator. The coordinator would check that they make sense and that there are no duplicates.

When a project is new, volunteers are more willing to get involved. The problem is when the project gets old and not as exciting. However, by then, hopefully there will be many people using the software.
 
Suppose that in 6 months, the original volunteers have moved on to other projects. Hopefully by then a few hundred people are using the software and relying on it. There may come a month when some days go by after a meeting and we have no completed transcript to post. 

We could then show a banner when someone tries to access the software. It would say that we ran short of volunteers this month and ask if they would consider volunteering. We could also send a text message or email with that information to everyone who is signed up for alerts. 

This component is a very critical one for entire project. The entire project depends on the meaningfulness of the topic names that are assigned. Most of the functionality depends on the topic:
    * Seeing what topic were discussed at a meeting.
    * Seeing what an official said on a topic
    * Being alerted when a topic is discussed.

If the job of assigning topic names is successful, we may want to also let volunteers assign each topic to a "Category". 
"Categories" refer to broad divisions of what a government deals with. For example: local business, environment, animals, traffic, crime, town events, sanitation, zoning, etc. "Topics" refer to specific items of discussion. For example: "Re-zoning of East Main Street", "Hiring of additional Police". Topics may fall under more than one category.

Searches and alerts could then also be done on a category name, in addition to a topic name.

## Workflow

This is a plug-in for the CMS to handle the workflow associated with creating transcripts. It functions include:
* Allow a volunteer to choose from recordings that require transcripts.
* Maintain the status of the work performed on each transcript.
* Move the completed transcripts into a directory from which they will be pulled.

## Format existing transcripts

This component will convert downloaded transcripts into a standard format. This make it easier to extract the information for populating the database.
On a scheduled basis, this process will check the download directories for new transcripts. Associated with each download directory will be a sub-component capable of converting these transcripts.
If some government entity creates transcripts of its meetings, the format that it uses will most likely be unique. For example, maybe it will include a list of attending members. Maybe it will insert section headings, line numbers or time-elapsed indicators.
If a volunteer programmer want to write a module for their local government, he/she should be allowed to use whatever language in which they are most comfortable. Each module will be specific to some specific government entity.

## Phone App to Record Meetings

If there are no available transcripts or recordings for a specific government body, a volunteer would need to record a meeting in person. The purpose of the phone app is to make it as easy as possible for someone to do this and send the recording to govmeeting.org.

When the app is installed, the person will be asked to enter information about the type of meetings to be recorded.
For each, they would enter:
* Government body name (For example: "Town Council")
* Location

When the person is about to record the meeting, they will:
* Start the app.
* Choose the government body to be recorded.
* Press "START" to start recording.
* Press STOP to stop recording.

After pressing STOP, the person can press:
* "RESUME" to resume recording
* "SEND" to send the recording to govmeeting.org
* "PLAY FROM START" to play from the start of recording.
* "PLAY LAST" to play from the last resume point.
* "ERASE ALL" to delete the entire recording.
* "ERASE LAST" to erase from the last resume point.

A primary goal is to keep the features as minimal as necessary. We want anyone to be able to do this with ease, regardless of technical skills.
When the person presses "SEND", both the recording and the information about the government entity is sent to govmeeting.org.

The editing functions are deliberately kept minimal (Erase All and Erase Last). We want to truthfully record all that was said. Possibly the "Erase" functions should not be included either. But they might be needed to remove technical problems with starting the recording.

## Media Storage

Video recordings of government meetings can amount to a lot of data storage. It would be best if we can use a external service for this, so that our web servers can free up this space.

Recordings which are made by volunteers should be submitted with a licensing/copyright status that will allow them to be stored on a site like Wikimedia Commons. Permission would need to be obtained to do this for recordings from other sources. Access to these files is needed primarily during the transcription phrase. But there may be additional features we want to build in the future that require the original recording.

The shorter segments that were created can be deleted after transcription and verification is complete. These short segments can always be re-created from the original full recording.