Tempus Central – Contractor Compliance Challenge
Complete Project Documentation
Documentation basis: This document was prepared by inspecting the contents of tempus-game-vercel.zip, including the HTML, JavaScript, Google Apps Script, configuration, Vercel configuration, and image assets. It describes what the supplied source code currently does. It does not claim that the application has been security-audited, deployed successfully, or tested end-to-end against the live Google Sheet.
1. Project overview
Project name: Tempus Central – Contractor Compliance Challenge
Main browser title: CAVE | Tempus Central Challenge
Admin browser title: Tempus Challenge | Admin
Assistant identity shown to players: CAVE – Tempus Central AI Assistant
Project type: Mobile-first browser-based interactive quiz, lead-capture and gift-allocation application
Primary purpose: Engage contractors / contractor-management stakeholders at a Tempus Central event or stall, assess their contractor-compliance processes with a five-question self-assessment, collect contact and operational information, invite interested participants to a live demo, allocate a gift, and make response data available to an admin dashboard and Excel export.
The experience is implemented as a conversational chat-style interface. The player answers questions by tapping option cards; the interface displays a score, a compliance level and a gift claim code.
1.1 Main capabilities present in the source
Collect a participant's name, company, mobile number, work email and designation.
Check whether the email has already played (browser-local check and, when configured, Google Apps Script check).
Ask five contractor-compliance self-assessment questions.
Award points for each answer, producing a score out of 100.
Classify the score into one of four levels.
Ask whether the participant wants to take part in a free live demo.
If the participant says yes, collect contractor workforce size, number of locations, contractor/compliance challenges, and canteen information.
If the participant has a canteen, ask how it is managed.
Allocate either a Premium Laptop Bag or a Surprise Gift according to eligibility and availability.
Generate a five-character claim code for the participant's screen.
Save/update the participant record in browser local storage and, when configured, post it to a Google Sheet through Google Apps Script.
Provide an admin login, response table, search, filters, row expansion to inspect quiz answers, refresh, summary statistics and Excel workbook export.
Provide a separate A4 QR-code desk-sign page that can generate a QR code for the deployed game URL and print/save the sign as PDF.
1.2 What the project is not shown to contain
The supplied source does not show:
A conventional backend server, REST API server or database other than Google Sheets.
A user account system or participant password login.
An admin user-management system or multiple admin roles.
A payment flow, subscription flow or online gift fulfilment system.
A server-side audit log for admin activity.
A gift redemption/validation screen for staff.
An automated email/SMS/WhatsApp notification system.
A consent/privacy notice or a data-retention/deletion workflow.
A formal analytics integration.
Automated tests or a build/test pipeline.
A package manager manifest such as package.json.
A frontend framework such as React, Vue or Angular. The game and admin are plain HTML, CSS and browser JavaScript.
These items should be treated as absent unless implemented separately outside the supplied ZIP.
2. Repository file inventory
The ZIP contains one project directory, tempus-game/, with the following files.
File
Supplied size
Role
index.html
28,854 bytes
Main player-facing game and quiz
admin.html
13,937 bytes
Admin login, dashboard, response table and Excel export
desk-sign.html
2,948 bytes
QR-code generator and printable A4 sign
apps-script.gs
5,875 bytes
Google Apps Script receiver, sheet writer, gift allocator and admin data endpoint
config.js
341 bytes
Shared Google Apps Script Web App URL configuration
vercel.json
7 lines
Vercel clean URL and response-header configuration
xlsx.full.min.js
639,123 bytes
Bundled SheetJS/XLSX browser library used for Excel export
logo.png
358 × 141 pixels
Tempus Central logo used in the game, admin and desk sign
laptop-bag.webp
760 × 715 pixels (reported by image decoder)
Product image shown for the laptop-bag prize
The ZIP also contains the enclosing tempus-game/ directory entry. File sizes and image dimensions are archive/decoder metadata; the source files themselves are the authority for application behaviour.
2.1 index.html
The main application. It contains:
HTML page structure.
Inline CSS for the mobile-first chat interface, score card, gift card, animations and responsive layout.
Inline JavaScript for the participant journey, question definitions, scoring, duplicate checks, gift claim request, local storage and Google Sheets synchronization.
A script reference to config.js.
The main game uses the following page title: CAVE | Tempus Central Challenge.
2.2 admin.html
The administration page. It contains:
Admin login UI.
Local-mode and connected-Google-Sheet modes.
Dashboard statistic tiles.
Search field and filters.
Response table with expandable answer details.
30-second automatic refresh after successful login.
Excel workbook creation and download using xlsx.full.min.js.
It loads config.js and xlsx.full.min.js.
2.3 desk-sign.html
A separate print page for the event desk:
Accepts the live game URL.
Creates a QR code using QRCode.js loaded from cdnjs.
Displays the Tempus Central logo and instructions.
Offers Print / Save as PDF.
Uses A4 print sizing.
2.4 apps-script.gs
Google Apps Script source intended to be attached to a Google Spreadsheet:
Creates/validates a Responses sheet and header row.
Accepts participant record updates through doPost.
Checks duplicate email gift history.
Reserves a gift through doGet?action=claim.
Checks duplicate email through doGet?action=check.
Returns all response rows to the admin page after an admin-key check.
Enforces a maximum of 99 Premium Laptop Bags using a script lock.
2.5 config.js
Defines the global configuration object:
window.TEMPUS_CONFIG = {
  sheetURL: "YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL"
};
In the supplied ZIP, sheetURL is already populated with a Google Apps Script Web App URL. The actual URL is intentionally not repeated in this documentation. Treat it as public endpoint configuration, not as a secret or password.
The game and admin page both read this value.
2.6 vercel.json
The supplied Vercel configuration sets:
cleanUrls: true
A one-hour public cache header for .png, .webp and .jpg assets.
X-Robots-Tag: noindex, nofollow for the /admin path.
The file does not define build commands, output directories, rewrites, functions or environment variables.
2.7 xlsx.full.min.js
A bundled minified third-party JavaScript library. The admin page uses its XLSX global to build and download an .xlsx workbook. The project does not include a package manifest or a separate npm installation step for this library.
2.8 Image assets
logo.png: used in the player header, admin header, QR sign and gift panel.
laptop-bag.webp: displayed in the Premium Laptop Bag prize stage.
The surprise gift is represented with a 🎁 emoji in the game rather than a separate image file.
3. User roles and pages
There are two practical user groups in the source:
3.1 Participant / player
Uses index.html:
Enters contact and company information.
Answers the compliance self-assessment.
Sees their score and level.
May request a live demo.
May answer additional operational questions.
Receives a gift result and claim code.
3.2 Admin / event operator
Uses admin.html:
Enters an admin password.
Views participant records.
Searches and filters records.
Expands a record to see all five question answers and their points.
Refreshes the data.
Downloads an Excel workbook.
The source does not define separate staff, manager, supervisor or super-admin roles.
3.3 Desk operator
Uses desk-sign.html to create/print a QR sign. This page does not itself validate or redeem gifts.
4. Participant journey – complete flow
The following sequence is implemented by the play() function in index.html.
Step 1 – Welcome
CAVE introduces itself as the AI assistant of Tempus Central.
The player is told:
There are five questions.
The result is a Contractor Compliance Score out of 100.
Every player wins a gift.
Step 2 – Participant details
The form collects five required fields:
Field
HTML input type / behaviour
Validation in source
Name
Text
Must not be blank
Company
Text
Must not be blank
Mobile number
Telephone input with numeric input mode
Digits-only length must be at least 10
Work email
Email
Must match a basic name@domain.tld-style regular expression
Designation
Text
Must not be blank
The form does not implement a maximum length, a country-specific phone-number validation, an email verification link or OTP verification.
After validation, the application checks whether the email has already played.
Step 3 – Duplicate-play check
The source checks in this order:
The browser's local-storage played list.
If a Google Apps Script URL is configured, it calls the script with action=check, the normalized email and the current session ID.
Email normalization is trim() plus lowercase.
If the email is found as already used:
The participant is told that each email can play only once.
A message asks them to show their earlier claim code at the Tempus Central desk.
The quiz does not proceed.
If the Google Apps Script check fails or times out, alreadyPlayed() catches the error and returns false. Therefore, a backend/network failure does not block the player from proceeding. This is a reliability and duplicate-control limitation.
Step 4 – Start record
After the participant passes the duplicate check:
A session ID is created from the current timestamp in base 36 plus a short random string.
A local date/time string is created using toLocaleString("en-IN").
The record is synchronized with status Started.
Step 5 – Five-question compliance self-assessment
Each question has four answer choices. The selected answer's points are added to the running score and saved.
Question 1 – Document and expiry tracking
Question: How do you track contractor documents (ID, licences, insurance) and their expiry dates?
Answer
Points
Automated system with expiry alerts
20
One central spreadsheet, updated manually
12
Papers and emails with different managers
5
No fixed process
0
Question 2 – Contractor onboarding
Question: How are new contractors onboarded?
Answer
Points
Digital self-service with automatic verification
20
Email plus manual forms (1 to 2 days)
12
Paper forms at the site
5
Depends on who is handling it
0
Question 3 – Attendance and timesheets
Question: How do you manage contractor attendance, timesheets and approvals?
Answer
Points
Digital capture with automatic approval workflow
20
Spreadsheets emailed weekly
12
Paper registers
5
Not tracked reliably
0
Question 4 – Audit readiness
Question: If an auditor asks for contractor compliance records today, how fast can you produce them?
Answer
Points
Within minutes, one click
20
A few hours to a day
12
Several days
5
We would not be ready
0
Question 5 – Statutory compliance
Question: How do you track statutory compliance (PF, ESIC, minimum wages, CLRA registers) for contract labour?
Answer
Points
Auto-tracked with monthly checks and alerts
20
Checked manually every month
12
Only when a problem comes up
5
Handled by the contractor, we do not verify
0
Step 6 – Score calculation
Each question contributes 0, 5, 12 or 20 points. There are five questions, so the maximum score is 100.
The selected answer and points are stored separately:
a1 through a5: answer text.
p1 through p5: points for each answer.
selfScore: running/final total.
The score is synchronized after each answer, with a status such as In progress (Q1 of 5).
Step 7 – Score levels
The source checks the score against these levels in this order:
Minimum score
Level
Colour
Message
80
Compliance Champion
Green #1fa463
You are well ahead. Tempus Central can help you stay audit-ready with even less effort.
50
On the Right Track
Purple #6b4fa3
Good base, but manual steps leave gaps. Automation can close them quickly.
25
At Risk
Amber #e8a317
Gaps in tracking can lead to penalties and site stoppages. A quick fix plan can help.
0
High Risk
Red #d9534f
Your contractor compliance needs urgent attention. Let us show you how to fix it fast.
The displayed score is animated. Confetti is triggered when the score is 50 or higher.
Step 8 – Live demo interest
After the score card, the participant is asked:
Would you like to participate in a free live demo of Tempus Central to fix these gaps? Our team is right here at the stall.
Choices:
Yes, I'd like to participate
No, thanks
If No:
demo is saved as No.
The record status becomes Quiz finished.
The player proceeds to gift allocation.
If Yes:
demo is saved as Yes.
The application asks additional operational questions.
Step 9 – Additional questions for demo requests
These questions appear only when the participant selects Yes.
9.1 Contractor workforce
Question: How many contractor workers do you manage?
Options:
Up to 100
101 to 199
200 to 499
500+
A selection is mandatory before moving forward.
9.2 Number of locations
Question: How many locations do you have for Tempus contractor solution?
The participant enters a text value. The source requires a non-empty answer, but it does not validate that the value is numeric.
9.3 Contractor/compliance challenges
Question: Do you face challenges in managing contractors and compliance?
Options:
Yes
No
9.4 Canteen at site
Question: Do you have a canteen at your site?
Options:
Yes
No
9.5 Canteen management – conditional
Only if the participant answered Yes to having a canteen:
Question: How do you manage your canteen today?
Options:
Manual coupon system
Digital centralized system
If the participant has no canteen, canteenMgmt remains blank.
The record status is updated as the player progresses through these questions.
Step 10 – Gift eligibility
The source defines:
workforce: ["Up to 100", "101 to 199", "200 to 499", "500+"]
laptopOptions: ["200 to 499", "500+"]
laptopLimit: 99
A participant is eligible to request the Laptop Bag only when both conditions are true:
demo is Yes.
workforce is either 200 to 499 or 500+.
All other participants receive the Surprise Gift.
The shared Google Apps Script enforces the maximum of 99 Laptop Bags. In local mode, the browser stores a local counter and applies the same numeric limit on that browser only.
Step 11 – Gift claim request
With a configured Google Apps Script URL, the game calls:
action=claim
id – current participant/session ID
email – normalized email
want=1 if eligible for the laptop bag, otherwise want=0
The server:
Checks whether another record with the same email has already received a gift.
Returns the existing gift if this same player/session already has one.
Allocates a Laptop Bag only if requested and fewer than 99 have been allocated.
Otherwise allocates a Surprise Gift.
Uses a script lock around the allocation to avoid two simultaneous claims exceeding the bag limit.
The game retries the claim request up to three times. If it cannot verify a response after retries, it falls back to showing a Surprise Gift. This fallback is not a confirmed server-side reservation.
Step 12 – Claim code and completion
A five-character code is generated using characters from:
ABCDEFGHJKLMNPQRSTUVWXYZ23456789
The character set omits some visually ambiguous characters (for example, I, O, 0 and 1).
The player sees:
Gift name.
Gift description.
Five-character claim code.
Instruction to show the screen at the Tempus Central desk.
The record is synchronized with:
status = Completed
selfScore
level
gift
code
The local played list is updated with the normalized email.
Important implementation detail: The code shown to the player is generated in the browser after the Apps Script gift claim response. The Apps Script reserves the gift but does not generate or validate this five-character claim code. The supplied project has no staff-facing redemption verification function.
Step 13 – Kiosk mode
If the game URL contains ?kiosk in its query string, a Next player button is displayed after completion. It reloads the page with ?kiosk=1.
The source does not clear browser local storage when moving to the next player. The played list therefore remains on the kiosk device, and a participant's email remains blocked from replaying on that browser.
5. Scoring model and interpretation
5.1 Total score
selfScore = p1 + p2 + p3 + p4 + p5
Maximum: 20 × 5 = 100.
Minimum: 0.
5.2 Possible score values
Each question awards 0, 5, 12 or 20 points. The score is therefore the sum of five values from that set.
5.3 Level boundary behaviour
The code uses LEVELS.find(level => score >= level.min). Since levels are ordered from highest to lowest:
80–100 → Compliance Champion
50–79 → On the Right Track
25–49 → At Risk
0–24 → High Risk
5.4 Interpretation caveat
This is a self-assessment / engagement score based on the answers selected by the participant. The source does not demonstrate a formal legal compliance audit, documentary verification, statutory calculation or independent validation. The score should not be represented as a certified compliance rating.
6. Data model – participant response record
The Google Apps Script defines a fixed 28-column header array:
Field
Meaning / source
id
Unique browser-generated participant/session ID
time
Localized date/time string created when the game session starts
status
Current journey status
name
Participant name
company
Company name
phone
Mobile number
email
Work email
designation
Job designation
selfScore
Total quiz score
level
Score category
a1
Answer to document/expiry question
a2
Answer to onboarding question
a3
Answer to attendance/timesheet question
a4
Answer to audit-readiness question
a5
Answer to statutory-compliance question
p1
Points for question 1
p2
Points for question 2
p3
Points for question 3
p4
Points for question 4
p5
Points for question 5
demo
Whether a live demo was requested
workforce
Contractor workforce range
locations
Number of locations entered as text
challenge
Whether contractor/compliance challenges are faced
canteen
Whether the site has a canteen
canteenMgmt
Canteen management method, if applicable
gift
Gift name
code
Five-character claim code displayed to the participant
6.1 Record status values found in the game
The game writes the following status text at different stages:
Started
In progress (Q1 of 5) through In progress (Q5 of 5)
Score done, demo not answered yet
Demo requested, workforce pending
Demo requested, locations pending
Demo requested, challenge pending
Demo requested, canteen pending
Demo requested, canteen method pending
Quiz finished
Completed
The Apps Script may also create a placeholder record with status Gift reserved when it reserves a gift before the full participant row has been written.
6.2 Update behaviour
The game uses the same id for the whole player session. The Apps Script doPost:
Searches for an existing row with the same ID.
Updates that row if found.
Appends a new row if not found.
Preserves an already-recorded gift and code if an incoming later update has an empty gift field, so a late update does not erase a reserved gift.
7. Data storage and synchronization
The project supports two modes.
7.1 Local browser mode
When no Google Apps Script URL is configured:
Participant records are stored in localStorage under leads.
Emails played on the device are stored under played.
The local laptop bag counter is stored under laptopsGiven.
The admin page reads leads from the same browser.
Local mode only contains data available in that same browser profile/device.
Local storage is not a shared database. It can be cleared by browser settings, is not synchronized between devices and is not a reliable central event record.
7.2 Google Sheets connected mode
When sheetURL is configured:
The game posts record updates to the Apps Script Web App using fetch() with mode: "no-cors" and a JSON request body sent as text/plain.
The game uses JSONP for duplicate-email checks and gift claims.
The admin page uses JSONP to request all rows, passing the admin key.
The Apps Script writes records into a Google Sheet tab named Responses.
The game also writes records to local storage even when Google Sheets is configured. Therefore local and central copies may both exist.
7.3 Google Sheet creation and header handling
The Apps Script uses the active spreadsheet and a sheet named Responses.
When the script runs:
If a Responses sheet exists and its first-row headers do not exactly match the expected 28 headers, it renames the old tab to Responses_old_ plus a timestamp, then creates a new Responses tab.
If no Responses tab exists, it creates one.
If the sheet is empty, it appends the header row.
It formats the phone and claim-code columns as text.
It freezes the first row.
The code does not migrate old records into the new header structure. It preserves the old tab by renaming it.
7.4 Script lock
The Apps Script uses LockService.getScriptLock() in:
doPost
claim_
The lock is waited on for up to 25 seconds. This is intended to serialize writes and gift allocation.
7.5 Data that is collected
The project collects personally identifiable contact information:
Name
Company
Mobile number
Work email
Designation
It also collects operational/business information about contractor management, locations, challenges and canteen operations, plus quiz answers and gift details.
The source does not include a visible privacy notice, explicit consent checkbox, retention period or participant data deletion mechanism. These should be addressed before collecting real event data.
8. Google Apps Script interface
The Apps Script exposes doPost(e) and doGet(e).
8.1 doPost(e) – save/update participant
Expected body:
JSON text in e.postData.contents.
Keys aligned with the 28 response headers.
Behaviour:
Acquire script lock.
Parse request JSON.
Get or create the Responses sheet.
Build a row in header order.
Find the row with the same id.
Update existing row or append a new row.
Preserve gift/code values if the incoming update omits them.
Release the lock.
Return plain text ok.
The source does not authenticate doPost requests or validate field types/lengths.
8.2 doGet?action=check – duplicate email check
Parameters:
action=check
email
id
Optional JSONP callback
Returns an object with:
ok: true
dup: true|false
The duplicate check scans existing response rows for the same normalized email, excluding the current ID, where a gift has already been recorded.
8.3 doGet?action=claim – reserve a gift
Parameters:
action=claim
id
email
want=1|0
Optional JSONP callback
Returns:
ok: true, gift: "laptop" for a laptop bag.
ok: true, gift: "surprise" for a surprise gift.
ok: false, dup: true if another record with that email already received a gift.
The Apps Script checks the existing gift for the same ID and returns the same gift if already reserved.
8.4 Default doGet – admin response listing
If the request is not check or claim, the script:
Compares the key query parameter with ADMIN_KEY.
Returns Wrong password if it does not match.
Reads all data from Responses.
Converts rows into objects using the header row.
Returns ok, rows and laptopLimit.
The admin page calls this endpoint through JSONP.
8.5 JSONP response behaviour
The helper reply_(p, out):
Serializes the response as JSON.
If callback matches the allowed callback-name regular expression, wraps the JSON in a JavaScript function call and returns JavaScript MIME type.
Otherwise returns JSON MIME type.
JSONP is used so browser pages hosted on a different domain can call the Apps Script endpoint without using a normal cross-origin fetch() response.
9. Gift allocation rules – exact source behaviour
9.1 Gift names
Laptop gift: Premium Laptop Bag
Other gift: Surprise Gift
9.2 Eligibility
The game sends want=1 only when:
Demo requested = Yes, and
Workforce = 200 to 499 or 500+.
Otherwise it sends want=0.
9.3 Limit
LAPTOP_LIMIT = 99.
The Apps Script counts response rows whose gift value is exactly Premium Laptop Bag. A new eligible claim receives a bag only while that count is less than 99.
9.4 Duplicate gift prevention
The Apps Script searches for another record with the same email and a non-empty gift. Email comparison is trimmed and lowercased. It excludes the current participant ID.
9.5 Important distinction: gift reservation vs physical redemption
The backend reserves a gift category. The project does not provide a secure staff redemption endpoint or a redeemed/not-redeemed field. A displayed code is not verified by the Apps Script. Staff would need a separate controlled process to validate and mark physical gift handover.
9.6 Local-mode difference
In local mode:
Laptop allocation count is kept in one browser's local storage.
There is no central count across multiple phones.
There is no shared duplicate check across devices.
There is no server-side gift reservation.
Local mode is useful for a local preview, not for controlling a real event's shared inventory across multiple devices.
10. Admin dashboard – features
10.1 Login
The admin page asks for an admin password.
Connected mode:
The password is sent as the key query parameter in a JSONP request.
The Apps Script checks it against ADMIN_KEY.
On success, the dashboard opens.
Local mode:
It reads the optional localPassword from TEMPUS_CONFIG.
If no local password is configured, the source does not enforce a password check in local mode.
After successful login, the key is stored in sessionStorage as tk and reused during the browser session.
10.2 Dashboard statistic tiles
The dashboard shows:
Players – total rows loaded.
Completed – rows whose status is exactly Completed.
Demo: Yes – rows where demo is exactly Yes.
Demo: No – rows where demo is exactly No.
Laptop bags given – count of gift values matching laptop, shown against the limit.
Surprise gifts – count of gift values matching surprise.
Average score – rounded average of numeric scores for records that have a level.
The player total includes records at different stages, not just completed records.
10.3 Search
The search field checks the following values:
Name
Company
Mobile
Email
Claim code
Designation
Locations
Search is case-insensitive.
10.4 Filters
Available filters:
All players
Demo: Yes
Demo: No
Laptop bag winners
Completed only
Incomplete only
“Incomplete only” means status is not exactly Completed.
10.5 Response table
Columns displayed:
Time
Name
Company
Mobile
Email
Designation
Score
Demo
Workforce
Locations
Challenges?
Canteen
Canteen method
Gift
Code
Status
10.6 Expandable row
Clicking a response row expands it to show:
Q1 Document & expiry tracking – answer and points
Q2 Contractor onboarding – answer and points
Q3 Attendance & timesheets – answer and points
Q4 Audit readiness – answer and points
Q5 Statutory compliance – answer and points
10.7 Refresh
The dashboard:
Refreshes automatically every 30 seconds after login.
Has a manual Refresh button.
Displays the number of visible records, total records, last updated time and refresh interval.
10.8 Excel export
The Download Excel action creates a workbook with three sheets.
Sheet 1 – All Responses
Includes:
Time, name, company, mobile, email and designation.
Score and level.
Each of the five question answers and points.
Demo request.
Contractor workforce.
Locations.
Contractor/compliance challenges.
Canteen and canteen management.
Gift and claim code.
Status.
Sheet 2 – Demo Requests
Includes only rows with demo === "Yes" and fields relevant to follow-up:
Contact details.
Workforce and locations.
Challenges and canteen information.
Score and level.
Gift and claim code.
If there are no demo requests, the sheet contains an informational row.
Sheet 3 – Summary
Includes:
Report title.
Report generation date/time.
Total players.
Completed count.
Demo Yes count.
Demo No count.
Laptop bags given and limit.
Surprise gifts given.
Average score.
Contractor workforce counts.
The downloaded filename follows:
Tempus-Challenge-Responses-YYYY-MM-DD.xlsx
11. QR desk sign
desk-sign.html is designed as an A4 printable sign.
11.1 On-screen controls
Text input for the live game URL.
Create QR button.
Print / Save as PDF button.
11.2 QR generation
The page loads QRCode.js version 1.0.0 from cdnjs:
https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js
The Create QR function:
Trims the URL.
Checks that it begins with http:// or https://.
Clears any previous QR code.
Generates a 360 × 360 QR code.
Uses dark colour #13203a and white background.
Uses high error correction level.
11.3 Printed sign content
Tempus Central logo.
“Scan. Play. Win!”
“Check your contractor compliance score”
QR code.
“1. Scan the QR code”
“2. Answer 5 quick questions”
“3. Get your score and collect a gift”
“Gifts for every player!”
11.4 Print styling
A4 portrait size.
Tools are hidden during print.
Page margins are set to zero.
The sign is styled with a blue border and a white background.
The QR library is loaded from a third-party CDN, so QR creation requires that script to be reachable by the browser.
12. UI, design and interaction details
12.1 Main game design
The game is a single-column mobile layout:
Maximum width: 480px.
Full viewport-height app container.
Purple brand palette.
Chat bubbles for assistant messages.
Right-aligned player response bubbles.
Option cards for multiple-choice questions.
Progress bar below the header.
Score chip in the header.
Footer branding.
Safe-area padding for mobile devices.
12.2 Main colour tokens
Token
Value
--p
#6b4fa3
--p2
#8a6fc4
--pl
#f3f0fa
--line
#e4dff0
--text
#1d1a2b
--muted
#6f6a82
--good
#1fa463
--warn
#e8a317
--bad
#d9534f
12.3 Animations
The source includes:
Typing indicator dots.
Message entrance animation.
Score chip bump animation.
Floating score points.
Animated score ring.
Confetti canvas.
Gift glow, shadow, float and sparkle effects.
12.4 Escaping
The game and admin pages define HTML-escaping helpers for values inserted into generated HTML. This is a useful defence against HTML injection in those specific rendering paths, but it does not replace server-side validation or a complete security review.
13. Hosting and deployment configuration
13.1 Vercel
The supplied vercel.json indicates that Vercel static hosting is intended.
The project consists of static files and does not require a build step based on the supplied source. A Vercel project can serve the HTML, JavaScript, CSS and image files directly.
Expected paths with clean URLs enabled may include:
/ → index.html
/admin → admin.html (depending on Vercel's static clean-URL mapping)
/desk-sign → desk-sign.html (depending on static clean-URL mapping)
The actual deployed paths should be tested after deployment.
13.2 Google Apps Script setup implied by source
The code expects:
A Google Spreadsheet to be used as the active spreadsheet.
apps-script.gs to be placed in that spreadsheet's Apps Script project.
The script to be deployed as a Web App.
The Web App URL to be configured in config.js.
The deployment to permit the required browser requests.
The admin page's error message specifically advises checking that the Apps Script is deployed with access set to “Anyone” if no response is received. The exact deployment access choice should be reviewed against the organisation's security policy.
13.3 Deployment sequence recommended for this source
Create or select the Google Spreadsheet.
Open its Apps Script editor.
Add the source from apps-script.gs.
Replace the admin-key placeholder with a new strong secret in the Apps Script editor.
Save and deploy as a Web App.
Confirm the spreadsheet is the script's active spreadsheet.
Copy the deployed Web App URL into config.js.
Upload the static project files to the Git repository.
Import/connect the repository in Vercel.
Deploy the static site.
Open the deployed game URL and test the participant journey.
Open the admin URL and test login, data loading, filters and Excel export.
Open the desk-sign page, generate a QR code using the deployed game URL, and test the QR code on another phone.
14. Security and privacy review – important findings
This section distinguishes observed implementation details from recommended improvements.
14.1 Original archive contains a hardcoded admin credential
The original apps-script.gs contains a literal admin password in source code. It must be treated as compromised once the source has been shared or committed to a repository.
Required action:
Replace it with a new unique strong secret.
Update the deployed Apps Script.
Do not commit the real secret to GitHub, including a private repository.
If the old value has ever been deployed or shared, rotate it.
Avoid putting the admin key in query strings where possible.
The GitHub-ready ZIP prepared separately replaces the literal value with a setup placeholder. This documentation does not reproduce the credential.
14.2 Admin key is passed in a URL
The admin page passes the key as a query parameter in the JSONP URL. Query strings can be exposed through browser history, server/request logs, monitoring systems and debugging tools.
Recommended improvement: Replace the JSONP admin read flow with a safer authenticated request design, or use an authenticated admin service. Do not rely on a long-lived password in a URL.
14.3 Public gift and duplicate-check endpoints
The Apps Script check and claim actions are handled before the admin-key check. This means those actions are callable without the admin key.
The claim endpoint accepts id, email and want from the browser. The server does not independently verify that:
The player completed the five questions.
The participant answered Yes to the demo.
The workforce is one of the eligible ranges.
The ID belongs to a genuine participant session.
The eligibility decision is therefore primarily made in client-side JavaScript. A user can potentially call the endpoint directly with a crafted request.
Recommended improvement: Recalculate eligibility on the server using a validated participant record and protect the claim operation against forged requests.
14.4 doPost does not authenticate or validate incoming records
The source accepts JSON and writes the fields into the sheet. It does not check a shared secret, validate required fields, enforce type/length limits or reject unexpected values.
Recommended improvement: Add server-side schema validation, rate limiting or abuse controls, request authentication appropriate to the architecture, and safe error handling.
14.5 Claim code is not server-validated
The game creates the claim code in the browser. The Apps Script stores the code when the final record is posted, but the gift-claim endpoint does not issue or validate that code. There is no redemption endpoint in the supplied source.
Recommended improvement: Generate a unique claim token on the server as part of the gift reservation, store it with the gift, and provide a staff-only redemption workflow that validates and marks the token as redeemed.
14.6 Network failure can weaken duplicate prevention
If the duplicate-check call fails, the game treats the participant as not previously played. If the gift-claim call fails three times, the game shows a Surprise Gift even though the server may not have recorded that fallback gift reservation.
Recommended improvement: Fail safely and show a retry/pending state when the central service is unavailable. Do not tell a player a gift is confirmed until the server confirms the reservation.
14.7 Local storage is not secure central storage
The local mode stores participant information and the played-email list in the browser. Anyone with access to that browser profile may be able to inspect or clear it. It is not a substitute for a central database.
14.8 Personal data and privacy
The game collects name, company, mobile, work email and designation. It also collects business-process information.
Before using this for real participants, add:
A clear privacy notice.
A purpose statement explaining why the information is collected.
Appropriate consent/acknowledgement for follow-up.
A retention and deletion policy.
Access restrictions for exported spreadsheets.
A process for handling participant requests to correct or delete their information.
14.9 Admin page indexing
The admin HTML includes noindex,nofollow, and the Vercel config adds X-Robots-Tag for /admin. These are crawler hints, not access control. The admin page must still be protected by proper authentication and authorization.
14.10 Third-party CDN dependencies
The desk sign loads QRCode.js from cdnjs. The project should confirm that the dependency is trusted, available and appropriately pinned. The XLSX library is bundled locally.
15. Functional and technical limitations / issues to verify
The following are observations from reading the code, not claims that each issue has been reproduced in a live deployment.
No server-side eligibility verification: Gift eligibility is decided in browser code; the claim endpoint trusts the browser's want parameter.
No claim-code redemption: The code is generated client-side and no staff verification flow exists.
No explicit server-side gift redemption state: There is no redeemed field in the 28-column schema.
No central offline queue: Failed fetch() requests are swallowed; the source does not queue and retry failed participant record updates later.
no-cors write response cannot be inspected: The game cannot read the Apps Script response body/status in this mode.
Duplicate check is fail-open: A failed Google Apps Script check returns false and allows play to continue.
Gift claim failure fallback: After retries, the player is shown a Surprise Gift without a confirmed server reservation.
No numeric validation for locations: The locations field accepts any non-empty text.
Phone validation is basic: It checks only for at least 10 digits after stripping non-digits.
No email verification: A syntactically plausible email is accepted without proving ownership.
No consent UI: The form does not show a privacy notice or consent checkbox.
No role-based admin access: There is one shared admin key.
Admin key stored in session storage: It is retained in the tab's session storage and also sent in the URL for each data request.
Local admin mode can have no password: If localPassword is not set, local-mode login does not reject an empty or arbitrary key.
Local duplicate protection is device-specific: Different phones can play with the same email if the central check is unavailable.
Local laptop inventory is device-specific: Multiple devices can each allocate up to the local limit.
Possible stale local data: Browser local storage may contain older participant records and played emails.
Sheet header mismatch behaviour: A mismatch renames the old Responses sheet and starts a new one; it does not migrate records.
No automated backup: Excel download is manual.
No automated tests: No test files or test scripts are included in the archive.
No dependency manifest: There is no package.json or lockfile to record dependencies.
No explicit error UI for record-post failures: The save request catches and ignores fetch errors.
Potential kiosk privacy concern: A kiosk device retains local played-email history and local participant records between players.
QR page depends on CDN availability: If QRCode.js cannot load, QR generation will fail.
Admin route behaviour should be tested: Vercel clean URL configuration is present, but the exact deployed /admin and /desk-sign routes should be verified.
Time consistency: The participant time is created with browser locale settings, while the spreadsheet script uses Asia/Kolkata for backup-sheet naming. The record timestamp is not a server-generated canonical timestamp.
No formal score methodology documentation in UI: The source contains the scoring values, but it does not explain that the score is a self-reported indicative assessment rather than an audit result.
No explicit accessibility testing: The source uses clickable buttons and labels, but keyboard, screen-reader, contrast and focus behaviour have not been verified end-to-end.
16. Suggested QA checklist
Use this checklist on a staging deployment before using the project at an event.
16.1 Main game
[ ]
Home page loads on Android Chrome.
[ ]
Home page loads on iPhone Safari.
[ ]
Logo loads.
[ ]
Welcome messages display.
[ ]
Empty name is rejected.
[ ]
Empty company is rejected.
[ ]
Invalid/short mobile number is rejected.
[ ]
Invalid email is rejected.
[ ]
Empty designation is rejected.
[ ]
Valid participant can start.
[ ]
All five questions appear in the correct order.
[ ]
Every answer option can be selected.
[ ]
Score increments by the expected points.
[ ]
Final score matches the five selected answers.
[ ]
Score level is correct at boundary values 24/25, 49/50 and 79/80.
[ ]
Progress bar reaches 100%.
[ ]
Demo Yes branch works.
[ ]
Demo No branch works.
[ ]
Workforce is mandatory.
[ ]
Location answer is mandatory.
[ ]
Challenge Yes/No works.
[ ]
Canteen Yes/No works.
[ ]
Canteen management appears only when canteen = Yes.
[ ]
Gift eligibility follows demo and workforce rules.
[ ]
Gift code is displayed.
[ ]
Completed record appears in admin dashboard.
[ ]
Replaying with the same email is blocked when the backend is available.
[ ]
Network failure behaviour is understood and documented.
16.2 Gift allocation
[ ]
Demo No always results in Surprise Gift.
[ ]
Demo Yes + Up to 100 results in Surprise Gift.
[ ]
Demo Yes + 101 to 199 results in Surprise Gift.
[ ]
Demo Yes + 200 to 499 is eligible for Laptop Bag.
[ ]
Demo Yes + 500+ is eligible for Laptop Bag.
[ ]
Bag allocation never exceeds 99 in shared backend mode.
[ ]
Same participant/session cannot receive a different second gift.
[ ]
Duplicate email cannot receive another gift.
[ ]
Simultaneous claims do not exceed the bag limit.
[ ]
Failed claim request does not falsely confirm an unreserved gift.
[ ]
Staff can validate the claim code (this requires a feature not present in the supplied source).
16.3 Google Sheets
[ ]
Apps Script is bound to the intended spreadsheet.
[ ]
Responses tab is created.
[ ]
Header names and order match the code.
[ ]
Phone numbers retain leading zeros and are stored as text.
[ ]
Claim codes are stored as text.
[ ]
Initial participant record is written.
[ ]
Each answer updates the same row.
[ ]
Demo responses update the same row.
[ ]
Gift reservation is reflected in the row.
[ ]
Completed record is saved.
[ ]
Old header mismatch behaviour is understood.
[ ]
Script deployment is accessible from the game.
[ ]
Admin data endpoint returns rows only after valid admin authentication.
16.4 Admin dashboard
[ ]
Admin page loads.
[ ]
Correct password opens dashboard.
[ ]
Incorrect password is rejected.
[ ]
All seven summary tiles show correct values.
[ ]
Search works by name.
[ ]
Search works by company.
[ ]
Search works by mobile.
[ ]
Search works by email.
[ ]
Search works by claim code.
[ ]
All six filters work.
[ ]
Clicking a row expands all five answers and points.
[ ]
Manual refresh works.
[ ]
Automatic refresh works.
[ ]
Excel workbook downloads.
[ ]
Workbook has All Responses, Demo Requests and Summary sheets.
[ ]
Exported values match the Google Sheet.
[ ]
Exported mobile numbers and claim codes remain intact.
16.5 QR sign and deployment
[ ]
Desk-sign page loads.
[ ]
Invalid URL is rejected.
[ ]
Valid Vercel URL generates QR.
[ ]
QR code opens the correct game on another phone.
[ ]
Logo appears on the printed page.
[ ]
Print preview is A4 portrait.
[ ]
Tools are hidden in print output.
[ ]
/, /admin and /desk-sign routes work on Vercel.
[ ]
Static assets load with correct casing.
[ ]
Admin page is not treated as publicly secured merely because it is noindex.
17. Recommended improvements – prioritised roadmap
These are recommendations, not features already present in the ZIP.
Priority 0 – Before real event use
Rotate the hardcoded admin credential and keep secrets out of Git.
Rework admin authentication so the secret is not sent in a URL.
Enforce gift eligibility on the server, not only in the browser.
Generate claim tokens on the server and build a staff redemption flow.
Add a privacy notice and appropriate consent/acknowledgement.
Validate incoming records on the server.
Decide what the game should do when the backend is unavailable; avoid claiming an unconfirmed gift.
Test the full 99-bag limit under concurrent claims.
Priority 1 – Operational reliability
Add a server-generated timestamp.
Add structured error responses and visible failure states.
Add safe retry/queue behaviour for participant record updates.
Add a daily spreadsheet backup/export process.
Add a staff-only gift redemption status and redeemed timestamp.
Add a way to correct a participant record.
Add a controlled data export process.
Add a staging spreadsheet and staging deployment separate from live event data.
Priority 2 – Product quality
Validate locations as a number or define the intended accepted format.
Improve phone validation for the target country/region.
Add email verification if duplicate prevention depends on email identity.
Add accessibility and keyboard-navigation improvements.
Add a clear restart/reset flow for kiosk operation without exposing previous participant data.
Add tests for scoring boundaries and gift allocation.
Document the scoring model for event staff.
Add event-specific configuration rather than editing source code for each event.
Priority 3 – Maintainability
Split inline CSS and JavaScript into separate files.
Introduce a dependency manifest or document pinned CDN/library versions.
Add linting and automated tests.
Add CI checks for syntax and deployment.
Add versioned releases and a changelog.
Document ownership and operational responsibility for the Google Sheet and Apps Script deployment.
18. Glossary
Term
Meaning in this project
CAVE
Name shown for the Tempus Central assistant in the player interface
Player
Person completing the quiz
Demo request
Participant's Yes/No response to a free live demo
Workforce
Contractor worker range selected by a demo-requesting participant
Self-score
Sum of the points from five self-assessment answers
Level
Score band: Compliance Champion, On the Right Track, At Risk or High Risk
Gift claim
Server-side reservation of Laptop Bag or Surprise Gift
Claim code
Five-character code generated in the browser and displayed to the player
Local mode
Browser-local storage mode when no Apps Script URL is configured
Connected mode
Mode using Google Apps Script and Google Sheets
JSONP
Script-tag based cross-origin request/response technique used by the game/admin
Responses
Google Sheet tab used to store participant records
Kiosk mode
Game URL mode enabled by a kiosk query parameter
ADMIN_KEY
Shared admin credential checked by the Apps Script
19. Quick reference – configuration values
Setting
Current source value / behaviour
Main page
index.html
Admin page
admin.html
Desk sign
desk-sign.html
Apps Script source
apps-script.gs
Shared config
config.js
Google Sheet URL
Populated in supplied config.js; do not treat as a secret
Main page maximum width
480px
Number of quiz questions
5
Points per question
0, 5, 12 or 20
Maximum score
100
Laptop-eligible workforce
200 to 499; 500+
Laptop bag limit
99
Admin refresh interval
30 seconds
JSONP admin request timeout
25 seconds
Game JSONP default timeout
12 seconds
Game gift-claim attempts
3
Gift code length
5 characters
Google Sheet tab
Responses
Google Sheet timezone used for backup-tab naming
Asia/Kolkata
QR code dimensions
360 × 360
QR error correction
High
QR print size
A4
20. Final project summary
Tempus Central is a static, mobile-first event engagement application built with plain HTML, CSS and JavaScript. Its central flow is a five-question contractor-compliance self-assessment followed by a score/level result, optional live-demo lead qualification and gift allocation. Google Apps Script and Google Sheets provide shared response storage and the central laptop-bag allocation counter. The admin page reads participant data, provides filtering and statistics, and exports a three-sheet Excel workbook. A separate page generates a printable A4 QR sign for the game.
The project is suitable for a controlled prototype or event workflow after configuration and testing. The supplied code should not be considered production-secure as-is: the original archive contains a hardcoded admin credential, admin authentication uses a query-string key, public endpoints trust client-supplied gift eligibility, claim codes are not server-validated, and the application has no built-in gift redemption or privacy-consent workflow. Resolve the Priority 0 items and complete the QA checklist before using it to collect real participant information or allocate physical gifts.
