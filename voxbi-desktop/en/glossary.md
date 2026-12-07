## Terms

### Voxbi

Voxbi is a SaaS cloud phone system made by Voxbi SA. It includes web and native desktop apps, native mobile apps, a time and attendance module named Tempus, a web admin panel, and business-grade routing and call-handling features. The name refers to the product family as a whole.

### Voxbi apps

Voxbi apps are the non-admin interfaces for Voxbi services, including phone, calendar integration, presence control, and Tempus. Apps are available on web browsers as PWAs that work on any device, and as native apps for Android, iOS, macOS, Windows, and Linux (experimental).

### Voxbi Desktop

Voxbi Desktop refers to both the native app and the web app for non-admin users. It lets users make and receive calls, transfer calls, set their presence and check other users' presence, log attendance (Tempus module), access their voicemail, and configure personal options.

### Tempus

Tempus is Voxbi's presence, badging, and time-and-attendance module. It includes a few HR-adjacent features — such as contracts — to support its calculations, but it is not a full-fledged HR tool. In the Voxbi apps and web interface, the Tempus tab lets users view badge logs, working hours balance, absences (including holidays), and home office status. Physical badge readers are also supported. Tempus is managed through Voxbi Cockpit.

### Extension

An extension is the short — typically two to four digits — internal number assigned to a person, a department, a call queue, or a device in a PBX. Dialing an extension initiates an internal call.

> **See also:** Extension vs. User

### Phone Number

A phone number is a publicly reachable number that a telecom provider assigns to your organization. You can move it to another carrier through number portability, but porting does not change which provider originally assigned it. Phone numbers are configured on a PBX, which routes each incoming call through a call flow to one or more [extensions](#extension), SIP devices, call queues, [IVRs](#ivr-interactive-voice-response), or other destinations. One PBX can have many phone numbers configured.

> **See also:** Direct Inward Dialing (DID)

### Desk Phone

A desk phone is a physical SIP phone that sits on a desk and registers to the PBX as a SIP device. Voxbi supports provisioning for many desk phone models from manufacturers such as Yealink, Snom, and Grandstream.

> **See also:** Provisioning

### IVR (Interactive Voice Response)

> Also known as: **auto-attendant**, **phone menu**

An IVR is an automated system that plays a recorded message to a caller and then responds to input — either keypresses (DTMF) or, in advanced systems, spoken words. As a call flow step, it presents a list of options and routes the call to different destinations based on the caller's choice. You set the prompt recording, each digit's destination, the timeout, and the default action when no valid key is pressed.

- **Keypress routing:** the caller dials a digit and the call goes to the destination mapped to that digit.
- **Default action:** what happens if the caller dials an unmapped digit or does nothing within the timeout.
- **Smart IVR:** an AI-powered variant that understands spoken requests instead of keypresses. Defined separately under [Smart IVR](#smart-ivr).
> **See also:** Call Queue, [Smart IVR](#smart-ivr)

### Smart IVR

A Smart IVR is an AI-powered [IVR](#ivr-interactive-voice-response) that understands spoken requests instead of relying on DTMF keypresses. The caller describes what they need in natural language — "I want to pay my invoice" or "connect me to support" — and the system routes them accordingly. Smart IVR is configured in Voxbi Cockpit as a call flow step.

> **See also:** [IVR (Interactive Voice Response)](#ivr-interactive-voice-response)

### Schedule (Time-based Routing)

> Also known as: **time condition**, **time-based routing**

A schedule is a call flow step that checks the current date and time and branches the call accordingly. You define time windows — business hours, lunch breaks, public holidays — and the call takes the "open" or "closed" path depending on when it arrives. One schedule can be reused across multiple call flows.

### Do Not Disturb (DND)

> Also known as: **DND**

Do Not Disturb is a status a user activates to stop incoming calls from ringing their devices. Calls that arrive while DND is on are treated as unanswered and follow the no-answer path — typically forwarding to [voicemail](#voicemail) or another destination. DND can be toggled from [Voxbi Desktop](#voxbi-desktop), Voxbi Mobile, or a desk phone.

### Call Forwarding

Call forwarding redirects incoming calls from one [extension](#extension) to another destination — an internal extension, an external [phone number](#phone-number), or [voicemail](#voicemail). Forwarding rules can apply always, when busy, or when unanswered after a set number of seconds.

> **See also:** User Forward

### Twinning (Fixed Mobile Convergence)

> Also known as: **FMC (Fixed Mobile Convergence)**, **simultaneous ring**

Twinning rings multiple devices simultaneously for the same [extension](#extension). When a call arrives, the desk phone and the mobile app ring at the same time. The first device answered takes the call; the others stop ringing. Twinning bridges fixed (desk) and mobile calling so users never miss a call because they stepped away from their desk.

### Mobile Twinning

Mobile twinning is [twinning](#twinning-fixed-mobile-convergence) applied specifically to a mobile phone number or the Voxbi Mobile app. When a call comes in on the user's [extension](#extension), their mobile device rings alongside their desk phone. The call stays within the Voxbi system, so transfers, recording, and reporting all work normally.

### Voicemail

Voicemail records a caller's message when a call goes unanswered or is directed there by a [call forwarding](#call-forwarding) rule or call flow. The user receives the recording by email or can listen to it in [Voxbi Desktop](#voxbi-desktop) or Voxbi Mobile. Each [extension](#extension) can have its own voicemail box with a personal greeting.

### Call Pickup

Call pickup lets one user answer a call that is ringing on another [extension](#extension). A directed pickup targets a specific extension by number. A group pickup answers the first ringing call within a shared pickup group. Both work from any SIP device without physically going to the ringing phone.

### Call Recording

Call recording captures the audio of a call and stores it as an audio file. Recording can be automatic (applied to all calls on a queue, extension, or trunk) or on-demand (started by the user during a call). Recordings are accessible in Voxbi Cockpit and are subject to local privacy and consent regulations.

### Conference

A conference call connects three or more participants in a shared audio session. Voxbi supports dial-in conference rooms where participants call a dedicated [extension](#extension) and enter a PIN to join. The organizer can manage participants — muting, removing, or locking the room — from [Voxbi Desktop](#voxbi-desktop) or Voxbi Cockpit.

### Mobile Number (telecom)

In the telecom context, a mobile number is a [phone number](#phone-number) from a mobile network range, identified by its country prefix (such as +352 6xx in Luxembourg). Businesses sometimes use mobile numbers as DIDs — for example, for staff who primarily work from a mobile device or for services that send and receive SMS. Mobile numbers follow different routing rules than geographic or national numbers.

> **See also:** FMC SIP Trunk

### Integration

An integration is a configured connection between Voxbi Cockpit and a third-party service. Once set up, data flows between the two systems automatically — for example, a CRM receives a log entry every time a call ends, or contacts from Microsoft 365 appear in the Voxbi directory. Each integration has its own setup page in Cockpit where you enter credentials, choose what to sync, and enable or disable the connection.

### Microsoft Teams Integration

The Microsoft Teams integration makes Teams the user-facing calling interface while Voxbi acts as the PBX underneath. Users make and receive business calls directly inside Teams without installing [Voxbi Desktop](#voxbi-desktop). All call flows, call queues, [schedules](#schedule-time-based-routing), and recording rules configured in Voxbi Cockpit still apply. The connection between Teams and Voxbi uses [Microsoft Teams Direct Routing](#microsoft-teams-direct-routing).

### Microsoft Teams Direct Routing

Direct Routing is the mechanism Microsoft provides for connecting an external PBX or carrier to Microsoft Teams. It uses a certified Session Border Controller (SBC) to carry calls between the Teams infrastructure and the Voxbi SIP trunk. Direct Routing is the alternative to Operator Connect: with Direct Routing you bring your own carrier and PBX; with Operator Connect, Microsoft manages the carrier relationship.

> **See also:** Operator Connect, [Microsoft Teams Integration](#microsoft-teams-integration)

### Time and Attendance

Time and attendance is the practice of recording when employees start and end work, how long they take for breaks, and when they are absent. Organizations use this data to verify that actual working hours match contracted hours, calculate overtime, process payroll, and meet legal reporting requirements. [Tempus](#tempus) is the time and attendance module built into Voxbi.

### Clock In / Clock Out

> Also known as: **punch in / punch out**, **time stamp**

Clocking in records the moment an employee starts a work period. Clocking out records when it ends. Together these two actions are the foundation of every attendance calculation in [Tempus](#tempus). An employee can clock in and out using a physical badge reader, the Voxbi Mobile or [Voxbi Desktop](#voxbi-desktop) apps, or directly from Voxbi Cockpit.

### Work Shift

A work shift is a scheduled work period with a defined start time, end time, and expected break duration. Shifts are assigned to individual employees and tell [Tempus](#tempus) what hours the employee is expected to work on a given day. Actual attendance events are compared against the shift to identify overtime, early departures, or missed clock-ins.

> **See also:** Work Schedule, [Overtime](#overtime)

### Absence

An absence is any period when an employee is not working during their scheduled hours. Absences include annual leave, sick leave, public holidays, home office days, unpaid leave, and any other category defined by the organization. Each absence type has its own balance and approval rules in [Tempus](#tempus).

> **See also:** [Leave Request](#leave-request), Contract Hours

### Leave Request

> Also known as: **absence request**, **holiday request**

A leave request is an employee's formal application for a planned [absence](#absence). The employee submits it through Voxbi Cockpit or the Voxbi apps, specifying the absence type and dates. A manager then reviews the request and approves or rejects it in Cockpit. When approved, [Tempus](#tempus) deducts the days from the employee's balance and updates the team calendar.

### Overtime

Overtime is the working time an employee accumulates beyond their contract hours or the hours defined in their [work shift](#work-shift). [Tempus](#tempus) calculates overtime from the difference between the actual hours recorded in attendance events and the expected hours in the employee's schedule. Depending on company policy, overtime may be approved automatically, sent to a manager for review, or compensated as additional [leave](#absence).

> **See also:** Contract Hours, [Work Shift](#work-shift)

### Break

A break is a pause within a [work shift](#work-shift). Breaks can be scheduled, defined as part of the shift, or recorded by the employee by clocking out and back in during the day. [Tempus](#tempus) tracks break time separately from productive hours, so a break is not counted toward the employee's worked time for the shift.

### Onsite / Remote / Home Office

Onsite, remote, and home office are presence types that an employee records when they [clock in](#clock-in--clock-out). They indicate where the employee is working from during that shift. The type is recorded on the time point and is visible to managers in Voxbi Cockpit. Organizations can configure which types are available and which [locations](#location) apply to each.

> **See also:** [Location](#location), Time Point

### Location

A location is a named physical site where employees can [clock in](#clock-in--clock-out), for example a specific office, a client site, or a warehouse. Each employee selects or is assigned a location at clock-in time. [Tempus](#tempus) records the chosen location on the time point and, when the employee's device provides GPS coordinates, it can compare the device's reported position against the location's configured geofence. A geofence mismatch is flagged for review but never blocks the clock-in.

> **See also:** Time Point, [Onsite / Remote / Home Office](#onsite--remote--home-office)

### Sub-status (Tempus)

A sub-status provides more detail within a main status. For example, "In a meeting" can be a sub-status of a "Busy" status, and "Client site" can be a sub-status of "Working." Sub-statuses appear in attendance records and reports, giving managers more granular visibility without adding complexity for employees who do not need the extra detail.

> **See also:** Status (Tempus)

### Recent Calls

A log of your last inbound and outbound calls, shown in reverse chronological order. Each entry shows the caller or destination, the time of the call, and its duration. Missed calls are marked separately so you can identify them at a glance. Tap any entry to call that number back.

> **See also:** Missed Call Notification

### Favorites

A list of contacts or [extensions](#extension) you have starred for quick access. Favorites appear near the top of the app so you can call or message your most-used contacts without searching the Directory.

> **See also:** Favorite Contact, [Speed Dial](#speed-dial)

### Speed Dial

A one-tap shortcut assigned to a specific phone number or [extension](#extension). Where [Favorites](#favorites) surface contacts you use often, a Speed Dial fires the call immediately without an extra tap to open the contact.

### Mute

Silences your microphone during an active call. The other party can no longer hear you, but the call stays connected. Your audio resumes when you unmute. Mute does not affect what you can hear.

> **See also:** In-Call Controls

### Away

A presence status that signals you are logged in but not at your desk. Calls still ring through unless you have also set [Call Forwarding](#call-forwarding) or [Do Not Disturb (DND)](#do-not-disturb-dnd). You can set Away manually, or the app may set it automatically after a period of inactivity, depending on your configuration.

### Ringtone

The sound your device plays when an incoming call arrives. Voxbi Desktop and Voxbi Mobile each let you choose a ringtone from the app settings. The ringtone plays regardless of whether the app is in the foreground, as long as [Do Not Disturb (DND)](#do-not-disturb-dnd) is off and your device volume is on.

### Call Recording (user)

See [Call Recording](#call-recording). If your administrator has granted you permission, you can start or stop recording your own calls from the In-Call Controls in Voxbi Desktop or Voxbi Mobile. Recordings are stored and accessed according to your organization's policy.

### Forwarding (user)

See User Forward. From the app settings you can set, change, or clear your own forwarding rules without contacting an administrator. Changes take effect immediately.

### Twinning (user)

See [Twinning (Fixed Mobile Convergence)](#twinning-fixed-mobile-convergence). From Voxbi Mobile you can enable or disable mobile twinning yourself. When twinning is on, calls to your [extension](#extension) ring on both your desk phone and your mobile simultaneously.

### Administrator

An administrator is a person with a login to Voxbi Cockpit who can configure the phone system. Depending on their role, an administrator may have full access to all settings or be limited to specific sections — for example, managing users but not billing. An administrator account is distinct from a regular user account, though one person can hold both.

### Phone Button

A phone button is a programmable key on a [desk phone](#desk-phone). Each button can be assigned a function: BLF, speed dial to an internal [extension](#extension) or external number, line key, call park, or a custom action supported by the phone model. Button assignments are configured in Voxbi Cockpit and delivered to the phone during provisioning.

> **See also:** BLF (Busy Lamp Field), Parent Device

### Call History

Call history is the list of CDRs for a tenant, viewable in Voxbi Cockpit. You can search by date range, phone number, [extension](#extension), call outcome, and other filters. From call history you can play back a recording if one exists, export records to a file, or drill into the details of a specific call.

> **See also:** CDR (Call Detail Record), Analytics

### Server

A server is the physical or virtual machine that runs the PBX software for a tenant. In a standard deployment, one server handles all call processing, routing, and media for that tenant. In a high availability setup, two servers are configured so one can take over if the other fails.

> **See also:** High Availability (HA), Failover

### Contact

A contact is a phone book entry stored in Voxbi Cockpit. It holds a name, company, and one or more phone numbers. Contacts appear in the dial pad search of [Voxbi Desktop](#voxbi-desktop) and Voxbi Mobile and are used to display caller names on incoming calls. A contact can be [global](#global-contact) — visible to everyone in the organization — or personal, visible only to the user who created it.

> **See also:** [Global Contact](#global-contact), Personal Contact, Contact Group

### Global Contact

A global contact is a [contact](#contact) visible to all users in the organization. Global contacts are typically managed by an [administrator](#administrator) in Voxbi Cockpit and include entries like partner companies, vendors, or shared customer numbers.

> **See also:** [Contact](#contact)

### Location (Cockpit)

A location is a named physical site configured in Voxbi Cockpit — an office, branch, or home. Locations give presence geographic context and can affect which outbound route a user's calls use, including the emergency caller ID the PBX presents when dialing emergency services.

> **See also:** Presence, Outbound Route

### Call Notes

Call notes are free-text annotations a user adds to a call record during or after a call. Notes are attached to the call entry in [call history](#call-history) and, when marked as shared, are visible to other users who view the same record.

> **See also:** [Call History](#call-history)

### Transfer (Attended / Blind)

See Attended Transfer and Blind Transfer. In the Voxbi 2 app, the transfer flow has two explicit actions during an active transfer:

- **Talk first** — puts the original caller on hold and calls the transfer target first (attended transfer).
- **Transfer now** — hands the call over immediately without speaking to the target (blind transfer).

The user can also **Give up** during an attended transfer to abandon the handover and return to the original caller.

> **See also:** Attended Transfer, Blind Transfer

### Noise Cancellation

Noise cancellation is an audio-processing feature that suppresses background sounds picked up by the microphone during a call or conference. When enabled, sounds like keyboard clicks, office noise, or ambient music are filtered out before the audio is sent to the other party. Noise cancellation is configurable in the audio settings and in the in-meeting **More actions** panel.

> **See also:** Codec (audio)

### Device Pair

A device pair is a saved combination of a microphone and speaker selected by the user in audio settings. Pairs can be named (for example, "Desk headset") and enabled or disabled. When a pair is active, Voxbi uses the paired devices for all calls without prompting the user to pick devices each time.

> **See also:** Audio Devices

### Validator

A validator is a person designated to review and approve or reject employee [leave requests](#leave-request), [home office requests](#home-office), and [timepoint corrections](#correction-tempus) in [Tempus](#tempus). Validators are configured in approval chains in Voxbi Cockpit. Each request shows which validator decided on it, visible in the **Accepted by** column of the absence list.

> **See also:** Approval Chain, [Leave Request](#leave-request)

### Recordings (Cockpit)

Recordings is the section of Voxbi Cockpit where [call recordings](#call-recording) are stored and managed. Administrators can play, download, or delete recordings, and configure retention policies that automatically remove recordings after a set number of days.

> **See also:** [Call Recording](#call-recording)

### Home Office

Home office is a presence status and a type of [absence](#absence) request indicating that an employee is working from home on a given day. In the Calendar and [Tempus](#tempus), home office days are tracked against a monthly allowance. Employees submit home office requests the same way they submit absence requests; approvals follow the configured approval chain.

> **See also:** [Absence](#absence), Home Office Balance

### Public Holiday

A public holiday is a nationally or regionally designated non-working day that appears on the Calendar and [Tempus](#tempus) calendars. Public holidays are pre-loaded based on the country and region configured for the tenant. They appear as a distinct color category and are excluded from [absence](#absence) calculations.

> **See also:** Calendar (Tempus), [Absence](#absence)

### Correction (Tempus)

A correction is an employee's request to change an existing time point — to adjust its timestamp, change its status, or remove it entirely. Corrections require a reason and are subject to approval. Each correction is recorded separately rather than overwriting the original time point, preserving the audit trail.

> **See also:** Time Point, Attendance Event

### Travel Time

Travel time is an additional time point entry that can be added to a day's record in [Tempus](#tempus) to account for time spent traveling to or from a work site. It is a separate entry that does not overlap with clock-in or clock-out records.

> **See also:** Time Point, Attendance Event

### Schedule (Tempus)

In [Tempus](#tempus), the Schedule tab shows the weekly home office slot allocation for the team — which employees are assigned to which days and sites. This is distinct from Work Schedule, which defines contracted working hours.

> **See also:** [Home Office](#home-office), Work Schedule
