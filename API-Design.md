## Jobs
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/jobs` | get all jobs | create new job | N/A | N/A |
| `/jobs/{jobId}` | get {jobId} | N/A | update {jobId} | delete job {jobId} |
| `/jobs/{jobId}/subjobs` | get all subjobs for {jobId} | create subjob for {jobId} | N/A | N/A |
| `/jobs/{jobId}/subjobs/{subjobId}` | get {subjobId} for {jobId} | N/A | update {subjobId} for {jobId} | delete subjob {subjobId} |
| `/jobs/{jobId}/users` | get all users assigned to {jobId} | assign user to {jobId} | N/A | remove user from {jobId} |

## Users
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/users` | get all users | create new user | N/A | N/A |
| `/users/{uid}` | get {uid} | N/A | update {uid} | delete user {uid} |
| `/users/{uid}/stars` | get stars for {uid} | N/A | update stars for {uid} | N/A |
| `/users/{uid}/jobs` | get all jobs for {uid} | assign job to {uid} | N/A | remove job from {uid} |
| `/users/{uid}/employers` | get all employers for {uid} | assign employer to {uid} | N/A | remove employer from {uid} |


## Employers
| Resource | GET | POST | PUT | DELETE|
| --- | --- | --- | --- | --- |
| `/employers/{empId}/users` | get all users for {empId} | assign user to {empId} | N/A | remove user from {empId} |
| `/employers/{empId}/jobs` | get all jobs for {empId} | assign job to {empId} | N/A | remove job from {empId} |