# Technical overview

This document describes the engineering skills demonstrated by the project at a level appropriate for a portfolio.

## Project summary

The system connects legislative meeting recordings to a transcription-job experience. A scraper discovers meetings and videos in Legistar, sends the signal to start a job, and downloads the video needed for processing. Users can see jobs in progress and review completed work through the interface.

The central problem is orchestration across systems and time: discovering work in an external source, retrieving a potentially large media file, running a long-lived processing task, and communicating its state to a user. This is a broader systems problem than calling a speech-recognition API.

## Skills represented

### Backend and workflow orchestration

- Integrating an external system with a downstream application workflow
- Turning discovered records into actionable jobs
- Coordinating a trigger, media retrieval, processing, and user-visible outcomes
- Designing around work that continues beyond a single HTTP request

### Scraping and integration

- Extracting useful meeting/recording information from a source application
- Relating source records to the media required by downstream processing
- Handling source availability and changes as integration concerns


### Media processing and AI (earlier snapshot)

The older repository documents experience or design work involving:

- Audio/video input and format normalization
- ffmpeg and yt-dlp media tooling
- Prerecorded and streaming transcription paths
- Speaker diarization as an optional transcription mode
- Transcript-to-meeting-minutes generation
- Producing downloadable transcript, minutes, and metadata artifacts

Treat these as technologies described by the earlier snapshot, not proof that each is part of the current Legistar workflow.

### Cloud and asynchronous processing (earlier snapshot)

The older technical snapshot references:

- Python and Flask for the web/API layer
- A separate worker and queue-based execution
- Azure Service Bus for job dispatch
- Azure Cosmos DB for job state and progress
- Azure Blob Storage for generated bundles
- Azure Speech and Azure OpenAI for AI processing
- Docker-oriented packaging and Azure Container Apps deployment notes
- GitHub Actions workflows for container image build/publishing

These are appropriate to mention as historical project context only. Avoid listing them as current production technology without confirming the latest implementation and obtaining approval.

## User experience

The available page screenshots demonstrate two important moments in a long-running workflow:

- **In progress:** The user can distinguish a submitted job that has not finished yet.
- **Completed:** The user can see that processing is done and review the result.

This is a simple but meaningful UX requirement: asynchronous processing needs a visible lifecycle, not just a successful submission message. Keep screenshot captions literal and avoid implying controls or results that are not visible.

## Engineering challenges

### 1. Connecting discovery to processing

The scraper and transcription workflow have separate responsibilities. The integration needs enough reliable meeting/recording information to associate discovered media with the job that will process it.

### 2. Media retrieval is a dependency

The job cannot process a video that has not been retrieved. Discovery, download, and processing may have different failure modes and durations, so the workflow must make their relationship understandable.

### 3. Long-running work needs observable state

Processing may take longer than a normal web request. A job-oriented flow gives the interface a way to show progress and completion without implying that work is instantaneous.

### 4. Partial failure and retries

External sources, downloads, queues, and AI services can fail independently. A production-ready system should define which failures are retryable, how repeated signals are handled, and how the user sees failure. The showcase makes no claims about the current implementation of those policies.

### 5. Safe disclosure

Because this work was done in an internship context, the showcase describes concepts and approved visuals rather than sharing source code, internal configuration, credentials, or real meeting information.

## Accurate way to describe the repository

The take-home repository is an incomplete brainstorming snapshot. It can help explain an earlier architecture and its technology choices, but it does not contain everything required to run the application. This showcase is therefore a project case study—not a runnable clone, deployment guide, or complete technical specification.
