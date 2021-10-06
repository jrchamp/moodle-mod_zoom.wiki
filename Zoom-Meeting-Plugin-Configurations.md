##  Setting up a Zoom meeting
Configurations for the Zoom Plugin can be found at: **Site Administration > Plugins > Activity modules > Zoom meeting**

| Setting | Description | Default |
| --- | --- | --- |
| Zoom API key |  | Empty |
| Zoom API secret |  | Empty |
| First able to join | The earliest a user can join a scheduled meeting (minutes before start). | 15 mins |
| Login types | Select all login types for user email lookup. Hold CTRL key to select multiple fields. (Options are listed in the order that lookup will be attempted) | Single sign-on |
| Number of licenses |  | 0 |
| Redefine licenses | If the number of your licenses exceeds those required, then when you create each new activity by the user, it will be assigned a PRO license by lowering the status of another user. The option is effective when the number of active PRO-licenses is more than 5. | No |
| Tracking fields | Enter the labels for tracking field(s) configured in Zoom to enable for Zoom activities. Mixed-case label names will be converted to lower case for use within Moodle. | Empty |

## Default Zoom settings
These settings define the defaults for all new Zoom meetings and webinars.

| Setting | Description | Default |
| --- | --- | --- |
| Recurring | Has no end date | No |
| Host video |  | Yes |
| Participants video |  | Yes |
| Audio options |  | VOIP and Telephony |
| Enable join before host |  | No |