# Legislative Meeting Transcription Workflow

A showcase with the purpose of describing the most recent addition to my project portfolio about discovering legislative meeting recordings, starting transcription jobs, and presenting job progress and results.

The workflow described here connects a scraper for Legistar with video retrieval and a transcription-job experience. The accompanying screenshots show the interface for in-progress and completed jobs.

## Project summary

The project addresses an end-to-end coordination problem: meeting recordings originate in an external legislative system, but users need them to enter a transcription workflow and see what happens next. The Legistar-facing scraper discovers a meeting and its recording, signals the workflow to start a job, and retrieves the video needed for that job. The web interface communicates when work is still in progress and when it has completed.

The key engineering challenge is not just converting audio to text. It is connecting external-source discovery, video availability, long-running processing, job state, and a user-facing result into one understandable workflow.

## Screenshots

| In progress | Completed |
|---|---|
| ![In-progress transcription job](Screenshots/MeetProcess.jpeg) | ![Completed transcription job](Screenshots/Records.jpeg) |

Additionally all other screens of the platform can be viewed in ![Screenshot folder](/Screenshots)

## High-level workflow

1. **Discover:** A scraper checks Legistar for a meeting and associated video.
2. **Signal:** The scraper sends the signal that starts a job.
3. **Retrieve:** The meeting video is downloaded for the job.
4. **Process:** The job enters the transcription workflow.
5. **Present:** The interface shows the job in progress and presents its completed state.

See [Architecture and data flow](Docs/architecture.md) for a diagram and explanation of component boundaries.

## Engineering themes

- **External-system integration:** Translate meeting and recording information into work that the downstream system can act on.
- **Media acquisition:** Retrieve video as a prerequisite to processing.
- **Long-running jobs:** Model transcription as work with a visible lifecycle rather than an immediate page response.
- **Status-oriented UX:** Give users clear in-progress and completed states.
- **Workflow coordination:** Keep discovery, job triggering, video retrieval, processing, and result presentation connected.
- **Operational resilience:** Consider failures such as missing recordings, download problems, delayed processing, and repeated job signals.

## Technical context

An earlier take-home/brainstorming repository documents a Python/Flask transcription application and an Azure-oriented asynchronous design. That snapshot references a separate API and queue worker, Azure Service Bus for job messages, Cosmos DB for job state, Blob Storage for output artifacts, ffmpeg and yt-dlp for media handling, Azure Speech for transcription, and Azure OpenAI for meeting-minute generation. It also describes browser pages for submission, live status/preview, and completed results.

That repository is an older, incomplete reference—not a runnable release, a definitive description of the current deployment, or the source of the newer Legistar scraper flow. Its contents should be treated as historical technical context only. The current showcase intentionally documents the verified system-level flow without claiming that every referenced service remains in use.

## Scope and ownership

This is a documentation and visual case study for work completed in an internship context. It does not include the internship source code, production configuration, credentials, or real meeting data. The older brainstorming snapshot is not redistributed here.

The descriptions explain the system, not an individual contribution claim. Any résumé-style statement about personal ownership should be limited to work personally completed and approved for disclosure.

## Further reading

- [Architecture and data flow](Docs/architecture.md)
- [Technical overview](Docs/technical-overview.md)

No performance, accuracy, scale, or reliability metrics are claimed because none are included in this showcase.
