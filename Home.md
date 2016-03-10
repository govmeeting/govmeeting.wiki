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

### 1. Obtain existing meeting transcripts
If transcripts of the meetings exist and can be obtained, they will be automatically converted into a format that the software can use. For example, PDF files will be converted into text files. If this is the case, we can skip the next two steps and proceed to "Tagging" below.

### 2. Obtain digital recording of meetings.
* In some instances, downloadable recordings of public meetings are available. In this case the software will automatically do the downloads.
* Sometimes meetings are broadcast on public access TV. It may be possible for a volunteer to obtain a copy of the digital recording from the station. Or it may be necessary for someone to connect their TV and computer and use software to capture the recording digitally.
* If neither are possible, a volunteer would need to personally attend the meeting and record it with a portable device.

### 3. Create a transcript of the meeting.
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

### 1. Create a database
A database will be automatically created from the information collected. It will allow the information to be searchable in many ways — by meeting type, date, speakers, topics, etc.

### 2. Create software to access the information
* Through direct searching or browsing.
* Receive alerts via email, text messages or on a smart phone app.
* Display various reports summarizing by topic, elected representative or both.
* Use an API (application programming interface) to allow access from other software programs.

## Why Two Systems

At the top-most level, the design consists two distinct systems

* Volunteer Site - that used by community volunteers to create the data
* Public Site - that used by the public to access the data

Technically, both could be merged into one. But the design is much cleaner if they are kept separate.

### 1. They differ greatly in functionality.
* The public website will be used by a large number of people. It will not require a sign-in to browse or search the data. It will use a simple sign-up for alerts. The application would perform better if  most of the processing is done within the browser. The server will send JSON data to a single-page type app in a browser or smartphone.
* The volunteer site will be used by a smaller number of people. It needs strong membership and role capabilities. It involves video processing. Much of the membership functions and video processing can be done on the server side.

### 2. Keeping them separate means much greater flexibility.
* It splits the complexity in half. This make the entire project twice as manageable.
* Two groups of developers can work in parallel on the final solution.
* The two halves can be built using separate technologies, allowing more skills to be harnessed. 
* Porting the software to other server and database technologies is made much simpler.

### 3. The interface between the two systems is quite simple.
* Transcript files from the volunteer site become the input to the public system.
* The directory containing these files will be monitored for changes. New and updated files will be processed by the public website and its database updated. This may involve just polling for changes once per day.