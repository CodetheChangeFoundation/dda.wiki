## Jobs
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/jobs` | get all jobs     | create new job | N/A | N/A |
| `/jobs/{jobId}` | get {jobId} | N/A | update {jobId} | delete {jobId} |
| `/jobs/{jobId}/subjobs` | get all subjobs for {jobId} | create subjob for {jobId} | N/A | N/A |
| `/jobs/{jobId}/subjobs/{subjobId}` | get {subjobId} for {jobId} | N/A | update {subjobId} for {jobId} | delete {subjobId} for {jobId} |
| `/jobs/{jobId}/users` | get all users assigned to {jobId} | N/A | N/A | N/A |