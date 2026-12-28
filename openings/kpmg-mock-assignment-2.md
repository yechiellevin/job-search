# Mock assignment 2 — External access to internal project files

## Project brief, questions, and assumptions

- A file-exchange portal hosted by a vendor.
- Users are employees of a professional-services firm and external consultants.
- The employees collaborate with the consultants on client engagements, and exchange files between them. The clients themselves are not party to any file exchanges.

### Identities

- Internal users (employees). Authenticated at portal with federated sign-in.
- External users (consultants). Authenticated by portal by invitation, with MFA (ideally; not verified).

### Data

- Contents of files hosted on portal
  - Client financial records
  - Client employee HR records (names, compensation)
  - Other similarly sensitive information

- Records of portal users and usage activities
  - Access logs
  - Authentication logs

### Workflows

- External user creation by invitation
- Assignment of external user to client engagement
- File upload
- File download
- Removal of expired files
- Seamless replacement of one external user by another (requested by sponsor)


## Prioritized risks

### Unauthorized use

- Internal user accessing data not belonging to his client engagements
- External user accessing data not belonging to engagements he works with
- External user's colleague using improperly obtained link to access system/data
- Former employee or consultant using stale but not deprovisioned credentials

### Data leakage

- Data remains available for download after engagement's (or file's) expiration
- Data can be sent onwards or printed after download (this risk exists independently of the project, but perhaps the project provides an opportunity to mitigate it)

### Data integrity

= Files stored on portal can be manipulated.

## Controls and evidence

#### User authentication

Federated identity already specified; MFA enforcement by vendor required for external users.

MFA should be subject to expiration and renewal at reasonable intervals.

Invitation links for initial access must be tied to the initial email recipient. If they are forwarded, they won't work for the recipient.

Recipients of forwarded data links must sign in using their own credentials. Authorization must be approved by the engagement coordinator. The sender of the link and the recipient's supervisor can vouch for the recipient in advance to speed the process.

When a user leaves an engagement, their access to it must be revoked. When a user or consultant leaves their respective organization, or if they no longer require access to client engagements, their portal account must be disabled.

Anyone whose access has been revoked must not be able to use an old link to reestablish connection. The portal must maintain a list of identities whose access has been revoked. The access approval process must begin with checking the access revocation list. Only then will the access attempt proceed with getting coordinator approval.

#### Data access

Data segmentation -- Data for each client engagement to be stored in separate workspaces, inaccessible from each other. Responsible: vendor

Group- and Role-based permissions to be assigned per client engagement. Responsible: engagement coordinator (in collaboration with vendor if necessary). Accountable: IT

#### Log handling

Activities to be logged:

- User creation (incl. email/ID)
- Assignment of user to client engagement
- File upload
- File download
- Removal of expired files
- Engagement termination
- New user via file download link (including record of approval)
- Access grants, changes, and revocations


Firm's IT to have read access to log files on portal. If portal's log retention policy is less strict than firm's, IT is to be notified in advance of any log rotation or archival and advised to download the logs.

## Decision

### Conditions to launch pilot (to be confirmed by sandbox if needed)

- Confirm with vendor that MFA enforcement is supported. Implementation is mandatory to embark on pilot with real data.
- Confirm that vendor requires recipients of forwarded links to sign in *and*  be approved by the coordinator. Recipient's supervisor or counterpart (link's sender) can vouch for recipient.
- Sandbox (dummy files) to determine that portal works and that unauthorized users can't access portal or files.

### Criteria to be confirmed by pilot

- Workflows are made easier
- Use of email attachments to send files drops
- Test approval process for recipients of forwarded file links to sign in. Try it with an unapproved recipient. Measure speed and convenience of approval process.
- Test that a removed or revoked user loses access, even through old links or existing sessions.
- Run a sample workflow to test the successful logging of the data enumerated above.

### After successful pilot -- goals of launch

- Users blocked from attaching files to emails addressed to / sent by consultant firms (or altogether)
