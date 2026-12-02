Yesterday:

- Fixed a bug where a user's Braze profiles were not merged after login/register
- Checked the UI/UX of toggling newsletter status on the My Account page, making sure an error message is shown when it fails
- Finished the Amplitude event list and handed it over to Jack to confirm
- Fixed the registration_complete Braze event not firing
- Debugged and documented which Braze events were not ported to the new codebase
- Debugged Braze canvas landing page user interests not syncing to the database

Today:

- Port the user interest webhook from the legacy code to the new codebase
- Implement the Braze events that were not ported to the new codebase
- Continue planning the Braze workspace merge

Blockers:

- None