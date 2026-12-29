# VerbaLoop architecture

```mermaid
flowchart TD
  A[Speaker A browser] --> S[Socket.IO room server]
  B[Speaker B browser] --> S
  S --> R[Room and turn managers]
  R --> T[Translation service]
  R --> M[Storage interface]
  M --> I[In-memory adapter]
  M --> D[(MongoDB adapter)]
  R --> Q[Conversation summary]
  T --> S
  S --> A
  S --> B
```

- `client/src/hooks/`: socket lifecycle and speech recognition/synthesis.
- `server/src/socket/`: room and turn lifecycle.
- `server/src/services/`: storage, translation, traffic control, summary, Redis integration.
- `shared/`: cross-boundary events, language config and types.

## Reliability and privacy

Cancel or supersede stale turns so late responses do not overwrite new ones. Validate room capacity and supported language codes. Treat transcripts and audio as user data; never include conversation content or live API credentials in test fixtures or logs. Test in-memory storage and traffic behavior independently of provider availability.

Provider-dependent translation and full session acceptance checks need a separate controlled integration environment.
