Draft for Braze support:

Subject: /users/merge by email accepted (202) but no merge happened

Workspace: 1.0 Broadsheet (app group 619cb088e9ec491081cd7375)

We merge email-only duplicates into the identified profile with POST /users/merge:
  identifier_to_merge: { email: "dane@broadsheet.com.au", prioritization: ["unidentified", "most_recently_updated"] }
  identifier_to_keep:  { external_id: "vzua1F1OLxaGZSCfQ73CRkHfcy02" }

Sent twice, at 2026-12-01T14:39:20Z and 2026-12-01T15:22:04Z. Both returned 202 {"message":"success"}.
No profile was merged. Profiles with that email:
  690d8755d2559a0061fda400  external_id vzua1F1OLxaGZSCfQ73CRkHfcy02 (keeper)
  69fd500802b6c1007f18c07a  email-only, created via landing page
  6a2b43431955a5007fac2d95  email-only, created via landing page

The same request worked for other emails with one or two email-only copies, for example a
group with two email-only copies where one merged per request.

Questions:
1. Why was this merge not applied, and is there a log of the reason?
2. How does prioritization choose between two unidentified profiles, and what happens on a tie?
3. Is there a supported way to merge a specific email-only profile by braze_id?