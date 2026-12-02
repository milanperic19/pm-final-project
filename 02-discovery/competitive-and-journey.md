# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A fleet coordinator (dispatcher) who manages drivers and routes throughout the shift, making time-critical decisions while drivers wait for answers.
- **Goal, what is this user ultimately trying to achieve?:** To run the whole shift from one place, quickly: assigning and changing routes, keeping track of drivers and completing their shift tasks without leaving the platform.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** The coordinator reassigns a route, but the driver doesn't see it for 10–15 minutes and drives the wrong way. Meanwhile the dashboard still shows delivered stops as "in progress," so they can't trust it. They've given up on the platform for live coordination and run the shift from a WhatsApp group instead.
- **External tools, the outside platforms or tools the user is forced to use:** A WhatsApp group with their drivers, used as "the real system" for route changes and status updates, plus texts and calls from drivers confirming deliveries.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Reassign the route in RouteLogic.
Post the same change in the team WhatsApp group, because the app takes too long to deliver it and sends no alert.
Wait for drivers to confirm on WhatsApp, then watch them change course.
Check where stops really stand through WhatsApp and driver texts rather than the dashboard, which can be an hour behind.
Update RouteLogic later, or leave it out of date.
- **Core frustration, the exact moment the process feels most "broken":** Reassigning a route and watching the driver keep going the wrong way because the change hasn't reached them, while the dashboard shows stops as unfinished that were delivered an hour ago. The tool meant to coordinate the shift can't keep up with it, so every change has to be made twice.
- **The evidence, a specific quote or behavior from the research that proves this:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (Fleet dispatcher, UXR-02). "Status updates from drivers lag on my dashboard. A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board." (Dispatcher, night shift, UXR-09). The bug log backs this up: BUG-2044 (Critical) records reassignments taking 8–15 minutes to reach drivers with no push notification, and BUG-2072 records status changes taking 20–60 minutes to reach the dispatcher dashboard.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** Velocity Coordinator Journey.html
[Update with the GitHub link once the new file is committed]
