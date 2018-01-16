# Overview

The primary functions of the software are to:

* Register volunteers to use this service in their community
* Obtain transcripts of the municipality's government meetings.
* Extract and/or add metadata to the transcripts: section names, speakers, discussion topics, etc.
* Populate a database with the transcript text and metadata.
* Allow users to easily access transcripts.
* Allow users to easily search the database by subject, speaker, etc.
* Allow users to sign up for text or email alerts when specified subjects are discussed at future meetings.

The site "govmeeting.org" will provide a instance of the software that any municipality can use freely to host and process their transcripts. Local volunteers can register their own municipality to have their transcripts processed and hosted here.

But also any person or municipality can  elect to run this open-source software on their own hosts.

Currently "govmeeting.org" is run on a low-cost shared host. Hopefully, as many municipalities elect to use this site, it will need to be run on a cloud service like AWS or Azure, in order to dynamically increase capacity.

## Flowchart

[[https://github.com/govmeeting/govmeeting/blob/master/images/Flowchart.png|alt=flowchart]]

## Registering volunteers

The goal of the software is to make the process of obtaining and processing transcriptions as automated as possible. But there will still be some manual steps, which require local volunteers:
* Telling the software where to find online transcripts and meeting recordings
* Correcting errors in speech recognition software
* Adding metadata to raw transcripts
* Manually recording a meeting when this is needed


## Obtaining Transcripts

There are a number of ways this may be done:

### Online transcripts

Some larger municipalities and cities already produce online written trancripts. An automated process will upload them to the Govmeeting server.

### Printed Transcripts

If a municipality provides only printed transcripts, local volunteers will need to obtain, scan and upload them to the Govmeeting server

### Online Recordings

Many municipalities already record their meetings and have them available online. In this case, an automated process will:
* Upload them to the Govmeeting server.
* Auto-transribe the transcripts using Google's speech to text API.
* Provide software, by which community volunteers can make the needed corrections to the auto-transcribed text.

### No transcripts nor recordings

Many municipalities do not provide either transcripts nor recordings. A community volunteers would then need to record the meeting themselves. This could be done using any recording device including a smartphone.
* A smartphone recording app will be available for download. This will have features to facilitate recording and uploading the recording to the server.
* There will also be a web page to facitate uploading recordings that were made on other devices.






# Functional Components

## Phone app to record meetings

We will provide a phone app that a volunteer can use to record a public meeting and upload the recording to the website. This step can be skipped if there is either a recording or transcript already being produced.

A volunteer will log into the app to start a recording. The volunteer will need to have already been registered with the site for some specific community.

The app will provide just the basic recording functions: RECORD, PAUSE, RESUME. Editing functions should probably not be included, since we want a true and complete recording of the meeting.

When the person chooses to upload, both the recording and the information about the government body will be sent.

## Transcribe recording

We will make use of existing closed-captioning software to generate a "first-draft" transcription. For example, we can upload the video to YouTube and then extract the closed-captioning that Google generates.

## Make corrections

We will create an application that enables a volunteer to correct the first-draft transcription. This will display the video and the transcription side-by-side and allow the user to edit the mistakes. Speech-to-text technology is rapidly improving. This manual task will continually become less and less as the technology improves.

## Add extra information

There are certain pieces of necessary information that may need to be added:
* The name of the person speaking
* Indicator of the start of each section of the meeting. For example: Role call, reading prior minutes, etc.
* Tags to indicate the topic being discussed.

If we are using a transcript that was provided by the government, much of this information may already be present. But if we are using a transcribed recording, it will not be there.

We will write software that attempts to add some of this information automatically, for example, the meeting section indicators.
We will provide an application that enables volunteers to add missing information and/or correct that which was added automatically.

## Process transcript

Software will automatically process the completed transcripts and populate a database with the extracted information.

## Use information

There will be a general public system where people access this information. For example:
* They can see what each government official  said on a specific topic.
* They can sign up for alerts, via email or text messages, when specific topics are discussed.
* The information will be searchable in many ways — by meeting type, date, speakers, topics, etc.