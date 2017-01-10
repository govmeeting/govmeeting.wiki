# Functional Design

In rare cases, there may already be transcripts produced of local public meetings. Or maybe a local cable TV channel records the meetings and has these available online. But most often, neither of will be the case. 

Why not use meeting minutes if available?  Minutes are missing a lot of detail. They are a summary of what occurred. The minutes may just say "Mr Smith voiced an objection to the resolution." But what he actually said is not included.

We will describle the system workflow for the worst case, where neither a transcript or recording is available. If one or the other is available, then some of the workflow can be skipped.

Most of the workflow is automatic data processing. But there are some manual steps involved. We will design and implement software to make these manual steps as easy and fast as possible. It is envisioned that a small number of community volunteers will share in this effort. 

The software can use crowd-sourcing techniquess, so that a number of volunteers can each contribute just a few minutes of their time.

## Step 1 - Record the meeting

We will provide a phone app that a volunteer can use to record a public meeting and upload the recording to the website. This step can be skipped if there is either a recording or transcript already being produced.

A volunteer will log into the app to start a recording. The volunteer will need to have already been registered with the site for some specific community.

The app will provide just the basic recording functions: RECORD, PAUSE, RESUME. Editing functions should probably not be included, since we want a true and complete recording of the meeting.

When the person chooses to upload, both the recording and the information about the government body is sent to govmeeting.org.

## Step 2 - Transcribe the recording

We will make use of existing closed-captioning software to generate a "first-draft" transription. For example, we can upload the video to Youtube and then extract the closed-captioning that Google genearates.

## Step 3 - Correct the transcription

We will create an application that enables a volunteer to correct the first-draft transcription. This will display the video and the transcription side-by-side and allow the user to edit the mistakes. Speech-to-text technology is rapidly improving. This manual task will continually become less and less as the technology improves.

## Step 4 - Add information to the transcript

There are certain pieces of necessary information that may need to be added:
* The name of the person speaking
* Indicator of the start of each section of the meeting. For example: Role call, reading prior minutes, etc.
* Tags to indicate the topic being discussed.

If we are using a transcript that was provided by the government, much of this information may already be present. But if we are using a transcribed recording, it will not be there.

We will write software that attempts to add some of this information automatically, for example, the meeting section indicators.
We will provide an application that enables volunteers to add missing information nad/or correct that which was added automatically.

## Step 5 - Process the transcript

Software will automatically process the completed transcripts and populate a database with the extracted infomation.

## Step 6 - Use the information

There will be a general public system where people access this information. For example:
* They can see what each government official  said on a specific topic.
* They can sign up for alerts, via email or text messages, when specific topics are discussed.
* The information will be searchable in many ways — by meeting type, date, speakers, topics, etc.
