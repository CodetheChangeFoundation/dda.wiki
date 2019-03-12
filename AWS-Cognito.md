## DDA User Pool Settings
- Can be viewed by logging into the AWS Console, in the Cognito Dashboard.
- There are 2 user groups/roles: admin and employer.
- "User" role does not need group since they have no special privileges.

## DDA – AWS Cognito settings
Required fields for sign-up and sign-in are email, password

### Password Requirements
- 8 characters minimum
- Require numbers
- Require special character
- Require uppercase letters
- Require lowercase letters
* Accounts are verified with a verification link, sent to the sign-up email

## Useful Links
- [What is Amazon Cognito?](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [AWS Amplify Authentication API](https://aws-amplify.github.io/docs/js/authentication) used for sign-up, sign-in, and sign-out flow.