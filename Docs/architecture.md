# Architecture and data flow

This case study describes two related views of the system:

1. The **current high-level workflow**, based on the project description: a Legistar scraper discovers a meeting, signals a job, and downloads the video for processing.
2. The **earlier technical snapshot**, which documents a Python/Flask transcription application and an Azure-oriented queue-worker design.

The second view is historical context. It should not be read as proof that the older implementation is the current deployed architecture or that the take-home repository can run as-is.

## Current high-level workflow

```mermaid
flowchart LR
    LEGISTAR[Legistar] --> SCRAPER[Meeting and video scraper]
    SCRAPER --> SIGNAL[Job-start signal]
    SCRAPER --> DOWNLOAD[Download meeting video]
    SIGNAL --> JOB[Transcription job]
    DOWNLOAD --> JOB
    JOB --> PROCESS[Transcription processing]
    PROCESS --> STATUS[Job progress and completion]
    STATUS --> UI[In-progress and completed pages]
```

### Flow explained

1. **Meeting discovery:** The scraper reads the Legistar-facing source to find a meeting and its associated recording.
2. **Job signal:** When the scraper identifies work to process, it sends the signal that initiates the job.
3. **Video retrieval:** The meeting video is downloaded so it can be used by the transcription workflow.
4. **Transcription work:** The job processes the retrieved recording. The exact current provider and internal stages are intentionally not specified in this public diagram.
5. **Status and result:** The interface presents work that is in progress and makes completed work visible to the user.

This diagram captures the functional flow, not exact network or execution ordering. For example, a particular implementation may coordinate job creation and video download differently. It deliberately omits endpoints, message schemas, internal service names, hostnames, and deployment identifiers.


## Component responsibilities in the snapshot

| Component | Responsibility described by the snapshot |
|---|---|
| Browser UI | Submit work, display transcript progress, provide controls, and present completed results |
| Flask API | Validate requests, create jobs, send queue messages, expose job status, and serve output |
| Queue worker | Consume jobs and perform longer-running media/transcription steps outside the request path |
| Service Bus | Decouple API requests from background processing |
| Cosmos DB | Persist job lifecycle state and incremental transcript snapshots |
| Media utilities | Save uploads, retrieve YouTube audio, and normalize media using ffmpeg/yt-dlp |
| Speech service | Transcribe prerecorded media or a live audio stream |
| Meeting-minutes service | Transform a transcript into structured meeting notes |
| Blob Storage | Store generated output bundles for archival/access |


## Job lifecycle

The earlier snapshot describes a lifecycle conceptually like:

```text
queued -> running -> completed
                  -> stopped
                  -> failed
```

The user-facing value is that a long-running operation has observable state: users can tell that work was accepted, see that it remains underway, and distinguish a finished result from a failed or stopped job. The exact statuses and transitions of the newer workflow should be confirmed before describing them as current behavior.

## Why use a separate worker? (historical design)

The older design moves expensive transcription work out of the web request path. The API can acknowledge a job without holding a request open while media is downloaded and processed. A queue creates a boundary between accepting work and executing it, while persistent job state lets the interface query progress independently of the worker process.

This approach introduces its own operational concerns—duplicate deliveries, transient failures, cancellation, status-write volume, and long-running queue locks. The earlier snapshot contains code for retry/dead-letter decisions, stop-flag polling, progress-write throttling, and lock renewal. These are useful discussion topics, not a guarantee of current production behavior.
