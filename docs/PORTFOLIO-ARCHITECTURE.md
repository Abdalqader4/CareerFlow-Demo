# CareerFlow — two honest demonstration environments

## Architecture

```mermaid
flowchart TB
    Source[Private CareerFlow source] --> RealBuild[Full-stack build]
    RealBuild --> UI[React / same-origin HTTPS]
    UI --> API[ASP.NET Core modular monolith]
    API --> SQL[(SQL Server / EF Core)]
    API --> CV[(Private PDF storage)]
    API --> AV[Private ClamAV adapter]
    API --> Keys[Persistent encrypted Data Protection keys]
    Source --> StaticBuild[Separate portfolio build]
    StaticBuild --> Export[Reviewed static-only export]
    Export --> Public[Separate public demo repository]
    Public --> Pages[GitHub Pages]
    Pages --> Browser[React + browser-only simulation model]
    Browser --> Local[(Namespaced fictional browser state)]
```

There is **no connection from the Pages simulation to the real API/SQL Server**. Compile-time portfolio mode selects a local adapter; normal builds retain real HTTPS/cookie/CSRF transport. HashRouter plus relative assets supports project-site subpaths and refresh without a server rewrite. CSP blocks network connections and form submissions in the static artifact. No service worker, real file picker, password field or credential persistence is used.

The browser stores only a schema version, fictional perspective, seed timestamp, known job/Candidate identifiers, sample-CV kind, application status/version and timeline. It never stores real files or profile text. Corrupt/incompatible storage restores fictional defaults; unavailable storage falls back to memory. Reset replaces only the `careerflow.portfolio.v1` key. Same-origin tabs can share state; this is not a transactional database or a security boundary. Each visitor's browser profile remains independent.

## Implemented full-stack ERD

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : grants
    USER ||--o| EMPLOYER_MEMBERSHIP : belongs
    COMPANY ||--o| EMPLOYER_MEMBERSHIP : owned_by
    COMPANY ||--o{ JOB : publishes
    USER ||--o{ JOB : creates
    USER ||--o{ CV_DOCUMENT : owns
    USER ||--o{ APPLICATION : submits
    JOB ||--o{ APPLICATION : receives
    COMPANY ||--o{ APPLICATION : scopes
    CV_DOCUMENT ||--o| APPLICATION : attached_to
    APPLICATION ||--|{ STATUS_EVENT : records
    USER ||--o{ STATUS_EVENT : acts
    JOB {
        guid Id PK
        guid CompanyId FK
        string Status
        datetime PublishedAt
        guid Version
    }
    APPLICATION {
        guid Id PK
        guid CandidateUserId FK
        guid JobId FK
        guid CompanyId FK
        guid CvDocumentId FK
        string Status
        guid Version
        datetime SubmittedAt
    }
    CV_DOCUMENT {
        guid Id PK
        guid CandidateUserId FK
        string State
        long SizeBytes
    }
    STATUS_EVENT {
        guid Id PK
        guid ApplicationId FK
        guid ActorUserId FK
        string Status
        datetime OccurredAt
    }
```

The unique Candidate/job application index arbitrates duplicates. Restrict foreign keys preserve history; CV Pending/Ready supports safe storage recovery. Employer membership scopes management queries. Actor IDs stay private; Candidate timeline DTOs expose status/time only. The static demo represents a small fictional subset in browser state and creates **none** of these SQL tables. Planned matching/profile entities are deliberately omitted from this implemented ERD.
