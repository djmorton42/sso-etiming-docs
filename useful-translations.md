---
title: "Useful translations"
description: "Québec French wording for the results and overlay views and the saved announcements, with where each phrase appears."
---

# Useful translations

French wording we used on the bilingual views for the Neo-Junior Championships. Reuse it for any bilingual meet so the same phrase reads the same way on every screen.

The live copy is in `shared/french-text.js` in the view package (Weblynx2-Sso-View-Package-Modern). The views show the French beside or under the English. Change a translation there, then refresh the browser sources in OBS.

## Start lists and results

| English | French | Where it appears |
| --- | --- | --- |
| Startlist | Liste de départ | Badge above the event name: STARTLIST · LISTE DE DÉPART |
| Unofficial results | Résultats non-officiels | Badge above the event name |
| Advancement | Avancement | Second line of the event name: ADVANCEMENT · AVANCEMENT (2 + 2) |
| Lane 3 | Couloir 3 | Small second line under the lane on each start list row |
| Pending | En attente | Results row for a skater who has not finished, on two lines |

## Race overlays

| English | French | Where it appears |
| --- | --- | --- |
| Bell lap | Dernier tour | Placard above the skaters |
| 5 laps to go | 5 tours à faire | Placard above the skaters; the number changes |

## Announcements and status screens

| English | French | Where it appears |
| --- | --- | --- |
| Live update | En direct | Label above the message on announcements, title, and the status screens |
| Track maintenance in progress... | Entretien de la glace en cours... | Second line on the track maintenance screen |
| Racing will resume shortly... | La compétition reprendra sous peu... | Second line on the racing resumes screen |
| Video review in progress... | Révision vidéo en cours... | Second line on the video review screen |

## Announcement favourites

These are saved announcements, not view text. They are in `appsettings.json` under `Announcements` → `Favourites`. Each one puts the English first, a blank line, then the French. Change the time to suit the day.

| English | French |
| --- | --- |
| Racing begins at 9am | Les courses débutent à 9 h |
| Racing begins at 8:30am | Les courses débutent à 8 h 30 |
| Racing resumes at 10:15am | Les courses reprennent à 10 h 15 |
| Thanks for watching! | Merci de nous avoir regardés! |
| Thanks for watching! Racing resumes tomorrow at 9am. | Merci de nous avoir regardés! Les courses reprendront demain à 9 h. |

## Writing notes

- Use Québec French: *couloir* for lane and *entretien de la glace* for ice maintenance.
- Use *Avancement* for the advancement rule (for example, 2 + 2). We first used *Critère*; feedback at a meet favoured *Avancement*.
- Write French times with a 24-hour clock and an *h*: *9 h*, *8 h 30*, *13 h 20*. Leave out am and pm.
- Keep the trailing "..." on the status screens so both lines match.
- In `french-text.js`, `{n}` is replaced with a number (laps left or lane). Apostrophes are fine; use « » instead of double quotes. Leave a value empty (`""`) to show the English alone.
