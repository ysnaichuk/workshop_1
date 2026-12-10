# The English app sends no email

2026-10-28 · IPR-4091 · LeoHR side verified 2026-12-10

`leo-english-blazor` posts events to LeoHR (`POST api/integrations/events`); LeoHR sends every English email from an HR-editable template (`english_level_changed`, `english_group_assigned`).

- The English app calls once, after its own save, with no retry: if LeoHR is down, the email is lost.
- It sends plain text; LeoHR builds the HTML. A new English email is a new LeoHR event type and template.
- Release LeoHR before the English app, or group events fail with 400.
