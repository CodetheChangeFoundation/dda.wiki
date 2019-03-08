## Jobs
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/jobs` | get all jobs | create new job | N/A | delete job |
| `/jobs/{jobId}` | get {jobId} | N/A | update {jobId} | N/A |
| `/jobs/{jobId}/subjobs` | get all subjobs for {jobId} | create subjob for {jobId} | N/A | delete subjob for {jobId} |
| `/jobs/{jobId}/subjobs/{subjobId}` | get {subjobId} for {jobId} | N/A | update {subjobId} for {jobId} | N/A |
| `/jobs/{jobId}/users` | get all users assigned to {jobId} | assign user to {jobId} | N/A | remove user from {jobId} |

## Users
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/users` | get all users | create new user | N/A | delete user |
| `/users/{uid}` | get {uid} | N/A | update {uid} | N/A |
| `/users/{uid}/stars` | get stars for {uid} | N/A | update stars for {uid} | N/A |
| `/users/{uid}/jobs` | get all jobs for {uid} | assign job to {uid} | N/A | remove job from {uid} |
| `/users/{uid}/employers` | get all employers for {uid} | assign employer to {uid} | N/A | remove employer from {uid} |


## Employers
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/employers/{empId}/users` | get all users for {empId} | assign user to {empId} | N/A | remove user from {empId} |