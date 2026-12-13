# Voxbi glossary

## Voxbi products and company

### Voxbi

Voxbi is a cloud phone system, delivered over the internet as a service, made by [Voxbi SA](#voxbi-sa).
The name refers to the product family as a whole.

### Voxbi One

Voxbi One is the self-onboarding, self-service version of Voxbi.
It runs on Voxbi's cloud infrastructure.
Support is available by email only.

### Voxbi Managed

Voxbi Managed is the version where a [reseller](#reseller) sets up and manages Voxbi on the client's behalf.
The reseller handles configuration, support, and the underlying infrastructure.
Today, [Mixvoip](#mixvoip) is the only reseller offering Voxbi Managed.
Mixvoip bundles it with its own services and hardware.

### Voxbi Cockpit

> Also known as: **Cockpit**

Voxbi Cockpit is the web-based admin panel for managing Voxbi phone systems.

### Voxbi apps

Voxbi apps are the non-admin interfaces for Voxbi services, including phone, calendar integration, presence control, and Tempus.

### Voxbi Desktop

Voxbi Desktop is the app for non-admin users, available as a native app and as a web app.

### Tempus

> Also known as: **time and attendance**

Tempus is Voxbi's presence, badging, and time-and-attendance module.
It includes a few human resources features, such as contracts, to support its calculations, but it is not a full-fledged human resources tool.
Physical badge readers are also supported.
Tempus is managed through [Voxbi Cockpit](#voxbi-cockpit).

### Voxbi SA

Voxbi SA is the software company that designs, builds, and sells the Voxbi product family.
It is part of the [Emios group](#emios-group).
Voxbi SA is always the top-tier technical support contact, regardless of the business arrangement.

### Emios group

> Also known as: **Emios**

Emios is the parent group that owns [Voxbi SA](#voxbi-sa), [Mixvoip](#mixvoip), and Datacenter.eu.
The three companies are operated separately.

### Mixvoip

Mixvoip is an accredited telecom carrier and IT services provider based in Luxembourg, with branches in Belgium, Germany, and France.
Mixvoip is both a Voxbi [distributor](#distributor) for Luxembourg and Belgium, and a Voxbi [reseller](#reseller) for [Voxbi Managed](#voxbi-managed) products.
Mixvoip SA is a separate company within the [Emios group](#emios-group).

### Distributor

A Voxbi distributor is a company that manages a roster of [resellers](#reseller) and decides which products and markets each reseller handles.
A distributor never sells Voxbi itself.
A company can be both a distributor and a [reseller](#reseller), and it resells Voxbi as a reseller.
There are currently only two registered Voxbi distributors: Voxbi SA and Mixvoip SA.
The distributor gives second-line (tier 2) support, and [Voxbi SA](#voxbi-sa) gives the support above that.
The exact split depends on the support contract the reseller agreed with the client.

### Reseller

A reseller is a company that sells and supports Voxbi for clients, always under a [distributor](#distributor).
A company that is both a distributor and a reseller must create and use a reseller entity in the [Partner portal](#partner-portal).
A reseller's role covers one or more of the following: selling, billing, onboarding, maintaining, and supporting clients.
The reseller gives first-line (tier 1) support, the distributor gives second-line (tier 2) support, and Voxbi SA gives the support above that.
The exact split depends on the support contract the reseller agreed with the client.

### Partner portal

The Partner portal is the web platform where [distributors](#distributor) and [resellers](#reseller) manage their Voxbi business.

## Phone system

### PBX

> Also known as: **phone system**, **business phone system**, **tenant**, **PBX instance**

A PBX (Private Branch Exchange) is a private phone system that manages calls within an organization and connects it to the public telephone network.
A PBX routes [internal calls](#internal-call) between [extensions](#extension), applies call rules, and controls which external [phone numbers](#phone-number) reach which people or departments.

### Cloud PBX

A cloud PBX is a [PBX](#pbx) that runs on internet-connected servers rather than on hardware installed at your office.
You manage it through a web interface like [Voxbi Cockpit](#voxbi-cockpit).
Calls travel over the internet using [SIP](#sip).
There is no upfront hardware to buy.
The cost is an ongoing subscription rather than a one-time capital investment.

### Extension

An extension is a short internal number on a [PBX](#pbx), such as 1000, that can belong to a user or to a phone.
Dialing an extension initiates an [internal call](#internal-call).

### DID (direct inward dialing)

> Also known as: **DDI (Direct Dialing Inward, common in Europe)**

A DID is a phone number that rings one extension directly, with no operator or menu in between.

By default a Voxbi PBX appends the extension to the root: if the root is +44 20 7946 0100, dialing +44 20 7946 0100 1000 rings extension 1000. More complex rules and number replacements are also possible.

### Phone number

A phone number is a publicly reachable number that belongs to one [PBX](#pbx).
The PBX sends incoming calls to an [extension](#extension), a user, a [SIP device](#sip-device) or a [call flow](#call-flow).
A phone number marked inactive receives no calls.

> Not to be confused with: [DID (direct inward dialing)](#did-direct-inward-dialing). Cockpit records a DID as a phone number.

### Number portability

> Also known as: **porting**, **LNP (local number portability)**

Number portability is the ability to move a [phone number](#phone-number) from one carrier to another without changing it.
When a customer signs up in Cockpit, **Bringing their own number** records the number as a port.
It does not use up the numbers the plan includes.

### SIP carrier

> Also known as: **carrier**, **SIP trunk**

A SIP carrier is a connection from the phone system through a provider's SIP server to the public phone network.
Each phone number has a default and a fallback carrier, and outgoing calls use the fallback when the default does not connect, except on busy or no answer.
Each carrier that admins add takes at most 50 simultaneous incoming calls.

> Not to be confused with: [Trunk SIP device](#trunk-sip-device)

### SIP device

> Also known as: **Phone / SIP device**, **phone**

A SIP device is a phone or third-party softphone that registers to the [PBX](#pbx) with [SIP](#sip), using a username and password.
Admins manage SIP devices in Cockpit under **Phones / SIP devices**.
[Voxbi Desktop](#voxbi-desktop) connects through WebRTC per user, not as a SIP device.

> Not to be confused with: [Trunk SIP device](#trunk-sip-device)

### Trunk SIP device

> Also known as: **parent SIP device**

A trunk SIP device is a Gigaset base station or SIP trunk gateway that other SIP devices register through.
In Cockpit, admins pick it as the **Parent SIP device** of a Gigaset handset or trunk device.
When admins turn a SIP trunk gateway off, its devices get no connection.

> Not to be confused with: [SIP trunk](#sip-carrier)

### Easy deploy

> Also known as: **Enable Easy Deploy**

"Easy deploy" is a Cockpit action that lets a phone fetch its configuration for a limited time with only its MAC (media access control) address.
Afterward, the MAC address alone gets the phone no configuration.
Admins with the permission "Easy deploy SIP phones" turn it on for one phone or several selected phones.

### Softphone

A softphone is an app, such as Voxbi Desktop, that makes and receives calls over a registered line.
Voxbi Desktop registers with a per-user WebRTC account over a WebSocket, not as a SIP device.
When a user's extension rings, the user's softphone rings with the user's SIP devices.

> Not to be confused with: [Deskphone](#deskphone)

### Deskphone

> Also known as: **desk phone**, **Auto deployed phone**

A deskphone is a physical SIP phone that registers with the [PBX](#pbx) as a [SIP device](#sip-device).
The phone system provisions Yealink, Fanvil and Gigaset phones.
[Voxbi Desktop](#voxbi-desktop) answers and ends calls on Yealink deskphones.

### Provisioning

> Also known as: **autoprovisioning**, **auto deployment**

Provisioning is the process in which a deskphone fetches its SIP account and server address from the phone system and registers without manual entry.
Cockpit needs the phone's MAC (media access control) address and shows the provisioning URL for Yealink and Gigaset phones.
Yealink phones fetch their configuration again daily between 02:00 and 03:59.

> Not to be confused with: [User provisioning](#user-provisioning). User provisioning syncs users from an outside system.

### Extension roaming

Extension roaming is a user permission that lets the user log in on a phone that then rings for the user's calls.
Calls from that phone count as the user's calls.
The phone needs its own **Allow login** switch on, and a phone assigned to an extension cannot be used for roaming.

## Call routing

### Call flow

A call flow is an ordered list of steps, such as an announcement or a queue, that runs on internal and external calls.
Extensions, phone numbers, IVR keys, keys that let a caller leave a queue and [incoming prefix routes](#incoming-prefix-route) can start a call flow.
When a call flow runs out of steps, the call ends.

> Not to be confused with: [IVR](#ivr-interactive-voice-response)

### Call flow step

A call flow step is one action in a [call flow](#call-flow), such as an announcement, an IVR, a queue or a hang-up.
The phone system runs active steps in order and stops once a step gets the call answered.
Keypress choices belong to the [IVR](#ivr-interactive-voice-response) that a step presents, not to the step itself.

### IVR (interactive voice response)

> Also known as: **auto-attendant**

An IVR is a keypad menu that plays an announcement and routes the caller by key to another IVR or a call flow.
Admins set each key's target in **IVR steps** and a **Default action** for callers who press no key.
With [Smart IVR](#smart-ivr) on, callers speak instead of pressing keys.

> Not to be confused with: [Call flow](#call-flow)

### Smart IVR

> Also known as: **Enable smart IVR**

A Smart IVR is an [IVR](#ivr-interactive-voice-response) that lets callers say what they want instead of pressing keys.
The phone system records the request and an AI service picks the call's extension.
The **Smart IVR** switch shows in the IVR form only on PBXes with early access and an AI profile.

> Not to be confused with: [AI assistant](#ai-assistant)

### AI assistant

An AI assistant is an AI agent that answers and places calls, set up in Cockpit under **AI assistants**.
The page has one card per provider: Famulor, Elora and Voxbi Assistant.
The AI chat that Voxbi Desktop opens from its top bar is a separate feature.

> Not to be confused with: [Smart IVR](#smart-ivr)

### Schedule

> Also known as: **business hours**

A schedule is a set of time rules that lets a **Call flow** step run only at matching dates and times.
Rules cover weekdays, fixed dates, recurring dates and specific periods, and the schedule matches when any rule matches.
Outside the schedule, the phone system skips the step and runs the next one.

> Not to be confused with: [Tempus schedule](#tempus-schedule)

### Queue

> Also known as: **call queue**

A queue is a set of members that the phone system rings for callers sent by a call flow's **Queue** step.
Members come from users, groups and [pools](#pool), filtered by the statuses the queue accepts.
When the wait ends or no member can take calls, the call flow runs its next step.

### Ring strategy

> Also known as: **ring policy**

A ring strategy is a [queue](#queue) setting that decides how the queue offers a waiting call to agents.
Cockpit offers Ring all, Round robin, Fewest calls, Random and Least recent.

> Not to be confused with: [Queue priority](#queue-priority)

### Queue priority

> Also known as: **queue weight**

Queue priority is a [queue](#queue) setting, Default or 10 to 100, that admins choose in Cockpit.
The phone system writes it as the queue's weight.

> Not to be confused with: [VIP contact](#vip-contact)

### VIP contact

> Also known as: **VIP**, **call priority**

A VIP contact is a [contact](#contact) marked **VIP** in Cockpit, whose incoming calls get a raised priority in queues.
A call from a VIP contact skips the called user's [call forwards](#call-forward) and [do not disturb](#do-not-disturb).

> Not to be confused with: [Queue priority](#queue-priority)

### Pool

A pool is a set of users that Cockpit picks by rules over groups, tags, languages and locations, instead of listing them by hand.
Call flow steps that ring users, [queues](#queue) and [multicasts](#multicast) can target a pool.
A pool holds only enabled users, updated each time Cockpit builds the phone system configuration.

> Not to be confused with: [Number pool](#caller-identity), [Absence pool](#rights). A number pool is a group's set of outgoing numbers, not a set of users. An absence pool is a Tempus balance in an employee's absence entitlements.

### Language

A language is a label that admins attach to users for a language they speak, and one user can carry several.
Call flow steps that ring users, [pools](#pool) and multicasts can target users by language.
Admins pick each name from a fixed list, and the name cannot change once created.

> Not to be confused with: [Phone language](#phone-language). Phone language sets the prompt language on calls reaching a user or PBX and the deskphone's screen language.

### Attribute

An attribute is a group, tag, location, [language](#language) or [pool](#pool) that sorts users, so call flows reach them without naming each user.
Admins manage them in Cockpit under **Attributes**, in the Configuration menu section.
Changing a user's attributes changes which calls reach the user, not the call flow.

### Outgoing call route

> Also known as: **Route outgoing calls**, **outbound route**

An outgoing call route is a rule that can set the [caller identity](#caller-identity) and [SIP carrier](#sip-carrier) of calls to numbers starting with its prefix.
A route applies to every user or chosen users and groups.

> Not to be confused with: [Incoming prefix route](#incoming-prefix-route)

### Incoming prefix route

An incoming prefix route is a rule that sends calls from numbers starting with a given prefix to its own [call flow](#call-flow).
It runs before the dialed number's routing and, unless **Is default call flow** is on, the call ends when its call flow ends.
A rule can be limited to some of the PBX's phone numbers.

> Not to be confused with: [Outgoing call route](#outgoing-call-route), [Blocked number](#blocked-number)

### Caller identity

> Also known as: **caller ID**, **number pool**

A caller identity is a phone number of the phone system, with optional extension digits, that outgoing calls show to the person called.
Admins set identities on the PBX, groups, users and SIP devices.
An [outgoing call route](#outgoing-call-route) can replace the shown number for dialed numbers starting with its prefix.

> Not to be confused with: [Pool](#pool). A pool is a set of users, not of phone numbers.

### Blocked number

> Also known as: **blacklist**

A blocked number is a phone number or prefix, listed by admins in Cockpit, whose calls are refused.
Each rule covers incoming calls, outgoing calls or both, and can be limited to some of the PBX's phone numbers.
Blocked incoming calls end before any call flow runs.

## Users and status

### Phone language

Phone language is a Cockpit setting on a PBX, user or SIP device that sets the language of calls reaching a PBX or user and the screen language of a deskphone.
The phone system plays the version of each sound file in that language when one exists.
Choices are English, German and French, and the same field on a phone / SIP device adds Dutch.

> Not to be confused with: [Language](#language). A language is a label that says which language a user speaks.

### User

A user is a person with an account in Voxbi Cockpit or the Voxbi apps.
A user has one [extension](#extension) or none, and an extension can belong to a phone or to nobody.
[Call forwards](#call-forward) and [do not disturb](#do-not-disturb) belong to the user, not to the extension.

> Not to be confused with: [Extension](#extension)

### Do not disturb

> Also known as: **DND**

Do not disturb is a user setting that stops incoming calls from ringing the user's phones, unless the caller is a [VIP contact](#vip-contact).
Internal callers hear that the user activated do not disturb; external callers hear nothing before the call ends.
Users switch it in Voxbi Desktop when admins enable **Allow DND (do not disturb)**.

> Not to be confused with: [Status](#status). Right to disconnect is a separate user switch. While the user's status is an unavailable one, it stops their mobile numbers and Teams from ringing with the extension.

### Call forward

> Also known as: **call forwarding**, **User forwards**

A call forward is a user's rule that sends incoming calls to a number, an extension or another user, or hangs up, on a condition.
The phone system honors Always, When busy, On logout, On DND and After 10 seconds.
Users set them in Voxbi Desktop under **Call forwards**, and admins in the **Forwards** section of the Cockpit user form.

> Not to be confused with: [Twinning](#twinning)

### Twinning

> Also known as: **mobile twinning**

A twinning is an extra destination, a mobile number or Microsoft Teams, that rings with a user's phones when the user is called.
A twinning can ring after a delay, and the first destination to answer takes the call.
Admins set twinnings in the Cockpit user form, and users set them in Voxbi Desktop under **Mobile twinnings**.

> Not to be confused with: [Call forward](#call-forward)

### Status

> Also known as: **presence**

A status is a user's presence, which admins define in Cockpit and users pick in the Voxbi Desktop status changer.
A call flow step or queue that lists statuses skips users in other statuses, and users with no status still ring.
Badge readers and Microsoft meetings can change the status.

> Not to be confused with: [Status group](#status-group), [Do not disturb](#do-not-disturb)

### Status group

> Also known as: **Availability**

A status group is one of five fixed classes, Available, Meeting, Busy, Away and Unavailable, that admins assign to statuses.
Queues and call flow steps match the status, not the status group.

> Not to be confused with: [Status](#status)

### Sub-status

> Also known as: **sub status**

A sub-status is a more detailed choice within a [status](#status), which admins link to it and users pick with it.
A status can require a sub-status or allow several.
A call flow step or queue can accept only some sub-statuses of a status.

### Voicemail

Voicemail is a call flow step that records a caller's message and emails the recording.
The step plays an optional sound file and a beep, records up to 20 minutes, and the flow runs the next step.
A call flow that runs out of steps ends the call, so there is no automatic voicemail.

### Call limitation

A call limitation is a set of four Cockpit switches on a user that control which outgoing call types the user can place.
The switches are **Allow national calls**, **Allow EU calls**, **Allow world calls** and **Allow premium calls**.
With all four off, the phone system refuses outgoing calls except to emergency numbers.

> Not to be confused with: [Blocked number](#blocked-number)

## Calls

### Incoming call

> Also known as: **inbound call**

An incoming call is a call arriving at a PBX phone number from a SIP carrier or at an extension from a colleague.
Each number's **Incoming call routing** sends it to a call flow, an extension, a user, a phone or SIP device, or rewrites the number.
Voxbi Desktop also labels a call from a colleague **Incoming internal**.

> Not to be confused with: [External call](#external-call). The phone system keeps direction and type apart, so an external call can be outgoing.

### Outgoing call

> Also known as: **outbound call**

An outgoing call is an external call to a number outside the PBX, sent through a SIP carrier.
A user or a call flow step that rings an external number starts it.
A blocked-number rule can stop it, and the caller hears a blocked announcement.

> Not to be confused with: [Outgoing call route](#outgoing-call-route)

### Internal call

An internal call is a call between two extensions of the same PBX.
Each extension has one call flow for internal calls and another for external calls.
Admins can set a default internal call flow on the PBX and on a group.

> Not to be confused with: [External call](#external-call)

### External call

An external call is a call with one side outside the PBX: an [incoming call](#incoming-call) from outside, or an [outgoing call](#outgoing-call).
A phone number, a group and the PBX can each set a default external call flow.
Do not disturb and forward rules can apply to external calls alone, filtered by the number the call arrived on.

> Not to be confused with: [Internal call](#internal-call)

### Attended transfer

> Also known as: **warm transfer**, **Talk first**

An attended transfer is a transfer in which the user talks to the target before handing over the caller.
In Voxbi Desktop, **Talk first** holds the caller and calls the target, and **Transfer now** completes it once the target answers.
In a transfer call template, the separate **Warm transfer** switch makes the assistant transfer only if the answerer agrees.

> Not to be confused with: [Blind transfer](#blind-transfer)

### Blind transfer

> Also known as: **Transfer now**

A blind transfer is a transfer that sends a call to an extension or an external number without first speaking to the destination.
In Voxbi Desktop the user chooses **Transfer**, types the number and presses **Transfer now** instead of **Talk first**.
If the call ends unanswered in the default call flow, the phone system rings the transferring user back.

> Not to be confused with: [Attended transfer](#attended-transfer)

### Call pickup

A call pickup is a feature that lets a user answer a call ringing on another extension by dialing * and the extension's number.
Voxbi Desktop shows a pickup icon (tooltip **Pick up this call**) and a right-click menu item (**Pick up the call ringing for \<name\>**) for colleagues in the user's group if the group has **Allow group call pickups** on.
[BLF](#blf-busy-lamp-field) keys pick up a user's call with * and the user's ID.

> Not to be confused with: [Pickup line](#pickup-line)

### Pickup line

> Also known as: **Line pickup**

A pickup line is a virtual line with no phone, which phones watch with a [BLF](#blf-busy-lamp-field) key and answer by pressing it.
Queues and call flow steps that ring users can ring pickup lines.
Admins manage them in Cockpit under **Pickup lines**, and a **Pickup** phone button watches one.

> Not to be confused with: [Call pickup](#call-pickup)

### Hold

> Also known as: **On hold**

Hold is a call action in Voxbi Desktop that pauses the call for both sides while the held party hears [music on hold](#music-on-hold).
The music is the default that admins choose in Cockpit under **Music on hold** in the PBX settings.
Voxbi Desktop also holds the current call by itself when the user starts or answers another call.

> Not to be confused with: [Mute](#mute). Mute cuts only the microphone, while hold pauses the whole call.

### Call flip

> Also known as: **Get call**, **flip**

A call flip is an action that moves a user's active call to another of their devices while the other party stays connected.
The user dials ### on the device that takes the call, or presses **Get call** in Voxbi Desktop.
If no call can be moved, the phone system plays an error sound and hangs up.

### Call recording

A call recording is an audio file of a call that the phone system writes, with the whole call and each side as separate files.
Admins set per user whether external calls, internal calls or both are recorded, and a **Start recording** call flow step also records.
Cockpit and Voxbi Desktop play recordings from the call details.

### Music on hold

Music on hold is the audio the phone system plays to a caller who is on hold or waiting in a [queue](#queue).
Admins upload files in Cockpit under **Music on hold** and set the music per PBX, per queue or in a call flow step.
Files play in random order, and admins can add messages as well as music.

### Announcement

> Also known as: **text-to-speech announcement**

An announcement is a [sound file](#sound-file) that the phone system plays to callers, uploaded as audio or generated from text.
A caller hears the variant matching the call's active language, or the main announcement if none matches.
The **Play Announcement** call flow step, an IVR menu and a multicast play announcements.

> Not to be confused with: [Music on hold](#music-on-hold)

### Multicast

> Also known as: **multicast paging**, **paging**

A multicast is a one-way broadcast that sends a user's live voice or a sound file to many devices.
Targets are users, phones, groups, tags, pools, locations and languages, and only Yealink phones get the multicast settings by provisioning.
Each PBX has 30 fixed multicasts, started from a call flow step, a phone button or the API.

## Voxbi Desktop

### Status changer

A status changer is a set of status buttons in [Voxbi Desktop](#voxbi-desktop) that change the user's own [status](#status).
Voxbi Desktop shows it to users whose admin turned on **Allow status changer** in Cockpit.
It shows the buttons of the [layout](#layout) that admins define in Cockpit under **Layouts**.

> Not to be confused with: [Status](#status)

### Conference

> Also known as: **conference room**, **My conferences**

A conference is a meeting room in [Voxbi Desktop](#voxbi-desktop) with a name and an invitation link, and it expires.
New conferences expire at 23:59 the day after they start, unless the creator picks 1 week, 1 month, 1 year or a custom date.
External people join through a shared invitation link or an SMS invitation.

> Not to be confused with: [Private conference](#private-conference)

### Private conference

A private conference is a [conference](#conference) that the conference list shows only to its host, admins and invited users.
Users set it with the **Private conference** checkbox, which is on by default.
In a private conference only the host and admins can invite others.

### Mute

> Also known as: **Unmute**

Mute is a call card button in [Voxbi Desktop](#voxbi-desktop) that cuts the user's microphone while the call stays connected.
Mute does not change what the user hears.
Each call starts unmuted.

> Not to be confused with: [Hold](#hold). Hold pauses the whole call, and the held party hears music on hold.

### Dialpad

> Also known as: **Keypad**

A dialpad is a number pad in [Voxbi Desktop](#voxbi-desktop) that types a phone number or [extension](#extension) into the number field.
While a call is connected, the pad sends [DTMF](#dtmf-dual-tone-multi-frequency) tones, for example to choose in a phone menu.
The pad on the call card is labeled **Keypad**.

### Latest calls

Latest calls is a block in the [Voxbi Desktop](#voxbi-desktop) sidebar that shows the user's last three calls.
It is off until the user turns it on in Settings, under **Phone**.
Each row opens a menu with **Open call detail**, and with **Call** when the row has a number.

> Not to be confused with: [Call history](#call-history)

### Favorite

> Also known as: **Favorites**, **favorite contact**, **Favorite user**

A favorite is a contact that a user marked with **Add Favorite** (the star button) in [Voxbi Desktop](#voxbi-desktop).
A favorite belongs to one user, and others do not see it.
Favorites are under the **Favorites** filter of the Contacts page.

> Not to be confused with: [Speed dial](#speed-dial)

### Speed dial

A speed dial is a code starting with *# that calls a contact's phone number when dialed from an internal phone.
Admins set the code on a contact's phone number in Cockpit, under **Speed dial**.
A code dialed on a call that is not internal, or that matches no contact, ends the call.

> Not to be confused with: [Phone button](#phone-button), [Favorite](#favorite)

### Directory

The directory is the phone system's list of colleagues and shared contacts that users search by name or extension.
Voxbi Desktop lists colleagues on the **Voxbi** page.
Admins choose who appears with the **Show in address book** switch.

> Not to be confused with: [Microsoft Entra ID](#microsoft-entra-id). Microsoft Entra ID is an outside company directory.

### Personal group

> Also known as: **Personal groups**, **User group**

A personal group is a named list of colleagues that a user makes in [Voxbi Desktop](#voxbi-desktop) to filter the **Voxbi** page.
Only its owner sees a personal group.
A user can start a [conference](#conference) that invites everyone in the group.

> Not to be confused with: [Group](#group), [Contact group](#contact)

### Missed call

> Also known as: **missed call notification**

A missed call is an incoming call that rang a user's device and went unanswered.
Voxbi Desktop counts today's missed calls that the user has not dismissed.
Admins set per user in Cockpit whether missed calls go by email, with **Send missed call via email**.

### Ringtone

A ringtone is the sound [Voxbi Desktop](#voxbi-desktop) plays for incoming calls, chosen in Settings under **Phone**.
Users choose from Classic, Pulse, Chime, Beacon, Aurora, Cascade and Amber, and Classic is the default.
In Cockpit, **Ringtone** is a separate field of the [call flow step](#call-flow-step) **Call settings**, with choices Ringtone 1 to Ringtone 5.

> Not to be confused with: [Call flow step](#call-flow-step)

### Deskphone mode

> Also known as: **Deskphone**

Deskphone mode is a [Voxbi Desktop](#voxbi-desktop) mode in which calls a user places in the app connect through the chosen [deskphone](#deskphone).
The user picks the deskphone in the top bar, which turns the mode on.
The mode turns off when no deskphone of the user is online.

### Call quality

> Also known as: **call quality indicator**

Call quality is a grade of Good, Degraded or Poor that [Voxbi Desktop](#voxbi-desktop) shows on the call card while a call is connected.
The grade comes from an estimated call quality score (mean opinion score) built from [jitter](#jitter), round-trip time and [packet loss](#packet-loss), or from the bitrate while no score exists.
Diagnostics shows the measured quality of the last call.

### Caller information

> Also known as: **caller card**, **caller insight card**, **caller context**

Caller information is a Voxbi Desktop panel that shows what Voxbi knows about the other party, from ringing until the call ends.
Its tabs are CRM (customer relationship management, Odoo), Smart IVR, ERP (enterprise resource planning, Nexus), Details, Contact and Recent calls, each shown only with content.
The panel hangs off the call card. In the fullscreen call view, the same tabs sit at the bottom of the call card.
**Auto show call details**, on by default, opens the panel by itself.

### Call notes

Call notes are free-text notes that users add in the call detail in History, in [Voxbi Desktop](#voxbi-desktop).
Each user writes at most one note per call, and others can only read it.
The other party never sees the notes.

> Not to be confused with: [AI summary](#ai-summary)

### AI summary

> Also known as: **Summary**, **Call summary**

An AI summary is a generated overview of a recorded call, shown under **Summary** in the call detail of History.
Admins switch it on in the PBX settings under **AI features**, which also turns on call recording.
Users need the permission **Access own call recordings and transcriptions** to see it.

> Not to be confused with: [Transcript](#transcript), [Smart IVR](#smart-ivr)

### Transcript

> Also known as: **AI transcript**

A transcript is a written record of a call, generated by the AI features of the [PBX](#pbx).
[Voxbi Desktop](#voxbi-desktop) shows it under **Transcript** in the call detail of History, with a label per speaker.
Users need the permission **Access own call recordings and transcriptions** to see it.

> Not to be confused with: [Call recording](#call-recording), [Smart IVR](#smart-ivr)

### Call sentiment

> Also known as: **Sentiment**, **Analyze call sentiment**

Call sentiment is an automatic rating of a recorded call's tone, which Cockpit shows as a label with a score.
Admins enable it with **Analyze call sentiment** in the PBX's AI features, and that setting also turns on [call recording](#call-recording).
Voxbi Desktop shows sentiment as numeric scores, not words.

### Noise cancellation

Noise cancellation is a switch in a [Voxbi Desktop](#voxbi-desktop) [conference](#conference) that turns on noise filtering in the meeting audio.
It sits under **Meeting settings**, in **Noise and camera**.
It is off until the user turns it on in the meeting.

> Not to be confused with: [Famulor integration](#famulor-integration). Famulor AI agents have their own Noise cancellation field in Cockpit.

### Device pair

> Also known as: **Preferred device pairs**, **Active device pair**

A device pair is a saved combination of one microphone and one speaker that [Voxbi Desktop](#voxbi-desktop) uses for calls while active.
Users create, name and enable pairs in Settings, Audio, under **Device pairs**.
When several are enabled, the first available one in the list is used.

> Not to be confused with: [Audio devices](#audio-devices)

### Audio devices

Audio devices are microphones and speakers that [Voxbi Desktop](#voxbi-desktop) uses for calls and conferences.
Users pick and test them in Settings, under **Audio**, in **Audio devices**.
During a connected call, the gear button on the call card, with the tooltip **Microphone and speaker**, switches them.

> Not to be confused with: [Device pair](#device-pair)

### Search

> Also known as: **command palette**

Search is the field in the [Voxbi Desktop](#voxbi-desktop) top bar that finds extensions, contacts and call history.
Cmd+K on macOS or Ctrl+K on Windows and Linux opens it.
It also returns actions, settings and pages the user can use.

### Contact source

> Also known as: **Source**

A contact source is a badge in the Voxbi Desktop contacts list that shows where a [contact](#contact) comes from or who sees it.
The badges are Odoo, Microsoft, Personal, Blocked, Private, Group and Global, and when several apply, Voxbi Desktop shows the first in this list.
Personal marks contacts from the computer's address book.

> Not to be confused with: [Private contact](#contact), [Global contact](#contact)

## Cockpit administration

### Keyword

> Also known as: **AI Keywords**

A keyword is a label in a PBX's keyword tree that the AI uses to classify calls and tickets.
Each keyword's **Prompt** tells the AI when to apply it, and keywords nest up to four levels deep.
The [Partner portal](#partner-portal)'s **Keyword mapping to call** switch turns classification on per PBX, and call details show the result under **AI classification**.

> Not to be confused with: [Tag](#tag)

### Call history

> Also known as: **CDR (call detail record)**, **call record**, **History**, **call history export**

Call history is the log of calls that Cockpit shows for a whole PBX and Voxbi Desktop for the signed-in user.
In Cockpit, admins with **Read call history** filter calls by date range, call type and extension, and export them.
Voxbi Desktop also shows a call's recording and transcript, if any.

> Not to be confused with: [Latest calls](#latest-calls)

### Administrator

> Also known as: **admin**

An administrator is a user whose role lets them sign in to Voxbi Cockpit and configure the phone system.
What an administrator can do depends on the [role](#role): the built-in **Voxbi Cockpit Admin** role, or a custom role.
A PBX keeps at least one enabled user with the Voxbi Cockpit Admin role.

### Role

A role is a named set of permissions that decides which Cockpit areas a user can open and which actions they can take.
Built-in roles are the same for every PBX and cannot be changed, and admins create custom roles up to a limit per PBX.
A role in use cannot be deleted.

> Not to be confused with: [Administrator](#administrator)

### Group

A group is a named set of users in Cockpit, and a user belongs to at most one group.
A group gives its members default internal and external call flows, outgoing numbers and phone buttons.
Queues, multicasts and call flow steps can target a group.

> Not to be confused with: [Personal group](#personal-group), [Contact group](#contact)

### Tag

A tag is a label that admins add to users and SIP devices in Cockpit, and each can carry several.
Call flow steps, pools and multicasts can target a tag.
Tag names are unique within a PBX and 3 to 64 characters long.

> Not to be confused with: [Group](#group)

### Phone button

A phone button is a programmable key on a deskphone, set to a type such as Extension, Speed dial or Multicast.
Admins set buttons in Cockpit on the PBX, a group, a user or a SIP device, and [provisioning](#provisioning) delivers them.
A higher level can lock a button, and users with permission set their own in Voxbi Desktop.

### BLF (busy lamp field)

> Also known as: **busy lamp key**

A BLF is a [deskphone](#deskphone) key whose light shows the live state of another extension.
In Cockpit it is a [phone button](#phone-button) of type **Extension**, or **Pickup** to watch a user or a [pickup line](#pickup-line).
An Extension key for an extension without a user becomes a plain speed dial key.

> Not to be confused with: [Speed dial](#speed-dial). A speed dial is a *# code that calls a contact's number.

### Queue status

Queue status is the live state of a [queue](#queue), and Voxbi Desktop shows it on the **Queues** page with waiting calls and available agents.

### Analytics

> Also known as: **Voxbi Analytics**

Analytics is a call dashboard built on call detail records that a reseller switches on for a customer PBX.
Users open it in a new tab from **Analytics** in Voxbi Desktop's top-left app menu, as viewers, not as administrators.

### Change log

A change log is a read-only list in Cockpit of configuration changes, each with the date, what changed and who or what made it.
Changes through the API, integrations and scheduled jobs are logged too.
Revealing a sensitive field writes an **Accessed** entry.

> Not to be confused with: [Call history](#call-history)

### Sound file

A sound file is an audio file in Cockpit that the phone system plays to callers, as an [announcement](#announcement) or as [music on hold](#music-on-hold).
Admins upload MP3, WAV, FLAC or AAC files up to 20 MB, and Cockpit converts the other formats to MP3.
**Sound files** in Cockpit opens Announcements, Music on hold and Default music on hold.

### Phone number request

> Also known as: **DID order**, **Request phone number**

A phone number request is an order in Cockpit for new phone numbers that the carrier provisions to the PBX.
Each request has a status, and some orders need [verification](#account-verification) documents for the address.
Once the request completes, the numbers appear in **Phone numbers**, active on the PBX.

> Not to be confused with: [Phone number](#phone-number)

### Account verification

> Also known as: **KYC (know your customer)**

Account verification is the Cockpit page that shows, for each address of a customer's account, whether it is verified and what is still needed.
Customers upload files or type identifiers there, each requested by the provider or required by the carrier.
The carrier can reject the documents of a verified address.

> Not to be confused with: [Phone number request](#phone-number-request). A phone number request is the order of a number.

### Phone number assignment

A phone number assignment is a link from a [phone number](#phone-number) to a user, a group or a device on its **Outgoing phone number** tab.

### Server

A server is a machine that runs the PBX software and hosts one or more [PBXes](#pbx).
Mixvoip super admins manage servers on the **Servers** support page, which customers do not see.
In a [failover](#failover) group a server is Master, Slave or Maintenance, and the master serves traffic while a slave stands by.

### Failover

> Also known as: **failover group**, **high availability**

Failover is the move of the master role to a standby server in the same set of servers that can take over from one another.
A standby is allowed to take over once the master has been silent toward Cockpit for the promotion guard time.
Only Mixvoip super admins see failover groups, and in Floating IP mode a change of master briefly interrupts calls on the shared IP address.

> Not to be confused with: [Server](#server). A server is one machine, and a failover group is the set of servers that can take over from one another.

### Push configuration

> Also known as: **Push**

Push configuration is the Cockpit action that makes the phone system download the pending Cockpit changes and reload.
The top bar button shows **Not pushed** with the number of pending changes, and an admin can lock pushes for the PBX.
**Push history** lists each push with the time, who pushed and the changes.

> Not to be confused with: [Configuration version](#configuration-version)

### Configuration version

> Also known as: **Version**, **PBX snapshot**

A configuration version is a saved copy of a PBX's telephony configuration that admins can restore.
Versions come from **Back up now**, a weekly backup, a safety backup before each restore and imported files.
A version holds no call history, call recordings, voicemail messages or Tempus time records.

> Not to be confused with: [Push configuration](#push-configuration)

### Template

> Also known as: **Template action**

A template is a saved set of user field values that admins apply to many users in Cockpit.
Applying a template writes only the fields the template overrides.
Admins target users, groups or all users, and applying it to more than 20 users runs in the background.

### Contact

> Also known as: **private contact**, **group contact**, **contact group**, **global contact**

A contact is an outside person or company stored in Cockpit with a name and phone numbers, which Voxbi Desktop offers when users dial.
A contact is private to one user, shared with groups, or global for the whole PBX.
The phone system shows a matching contact's name on calls and applies its VIP, blocking and call handling settings.

> Not to be confused with: [Extension](#extension)

### Location

A location is a named site in Cockpit, such as an office or a remote office, that admins assign users and phones to.
Call flow steps, pools and multicasts can target a location, and users pick it as a status if admins allow it.
[Tempus](#tempus) checks the device's GPS position against the location's geofence and does not block a mismatch.

### App switcher

> Also known as: **Switch app**

An app switcher is a button at the top of the Cockpit sidebar that moves an admin between Telephony, Tempus and Support apps.
It lists only the apps the admin can reach and appears only when there are at least two apps.
Support shows for Mixvoip super admins only.

## Tempus

### Timepoint

> Also known as: **Time point**

A timepoint is a Tempus record of one continuous period during which an employee has one status.
Clocking in opens a timepoint and clocking out closes it, from Voxbi Desktop, Cockpit or a [badge reader](#badge-reader).
Users see clock-ins and clock-outs in the Voxbi Desktop **Timepoints** tab and request a [correction](#correction) for a wrong one.

### Validation

> Also known as: **Pending validations**

A validation is an absence, home office or time correction request that waits for a [validator](#validator).
Validators approve or decline them on the Voxbi Desktop **Validations** tab or the Cockpit **Pending validations** page.
A request with no validator in any [approval chain](#approval-chain) stays pending until an admin decides it.

### Validator

A validator is a Tempus [employee](#employee) who approves or rejects absence, home office, or timepoint correction requests, and may also manage team schedules.
Admins set validators per step of an [approval chain](#approval-chain) in Cockpit, for each request type.

> Not to be confused with: [Validation](#validation), [Approval chain](#approval-chain). A validation is the pending request that a validator decides, and an approval chain routes it.

### Approval chain

An approval chain is a route in [Tempus](#tempus) that sets which [validators](#validator) approve requests such as absence and home office requests.
The chain asks its steps in order, and one rejection ends the request.
Admins set chains in Cockpit per employee or per department.

> Not to be confused with: [Validator](#validator)

### Correction

> Also known as: **Time point correction**

A correction is an employee's request to change, add or remove a [timepoint](#timepoint).
It stays Requested until a [validator](#validator) of the timepoint correction approval chain accepts or rejects it, or the employee withdraws it.
Each correction keeps the old and new values and can carry a reason.

### Work shift

A work shift is a weekly pattern of expected working hours, with one value per day from Monday to Sunday.
Admins assign a work shift to an employee from a start date, and one employee's assignments leave no gaps.
Tempus counts hours clocked beyond it as [overtime](#overtime), and it sets the hours an absence day costs.

> Not to be confused with: [Tempus schedule](#tempus-schedule)

### Tempus schedule

> Also known as: **Schedules**, **roster**, **work schedule**

A Tempus schedule is a weekly calendar of time slots, each with a start time, end time and recurrence, and assigned employees.
It covers whole [companies](#company), whole [departments](#department) or chosen employees, and only covered employees can be assigned to its slots.
It sets no expected hours, which come from the [work shift](#work-shift).

> Not to be confused with: [Schedule](#schedule), [Work shift](#work-shift)

### Time point overview

> Also known as: **timesheet**, **compliance report**

A time point overview is a Tempus report in Cockpit of an employee's worked time against expected time, per week and day.
Worked time comes from the clocked [timepoints](#timepoint), and expected time from the assigned [work shift](#work-shift).
The report exports to Excel and PDF.

### Absence

An absence is a Tempus record of a period when an employee does not work the expected hours, of type Legal, Special or Illness.
Employees request legal absences in Voxbi Desktop, admins add any absence type in Cockpit, and approval turns a request into the absence.
Legal and special leave share the holiday Rights and Taken totals, illness is tracked apart, and public holidays in the range do not count.

### Rights

> Also known as: **absence pool**, **entitlement pool**, **Rights breakdown**

Rights are the absence days an employee has for a year in Tempus, listed by type such as Legal, Rolled over, Age or Compensatory balance.
Remaining rights are the rights minus the approved absences taken.
Cockpit shows them under **Rights**, and Voxbi Desktop under **Rights breakdown** in the **Year overview**.

> Not to be confused with: [Pool](#pool), [Compensatory balance](#compensatory-balance)

### Absence request

> Also known as: **Holiday request**, **Leave request**

An absence request is an employee's request for a planned absence, sent from Voxbi Desktop with start and end dates.
A [validator](#validator) approves or rejects it on the Voxbi Desktop **Validations** tab, and approval turns it into the [absence](#absence).
Approval deducts the days from the balance, and Cockpit lists requests under **Holiday requests**.

### Special leave

> Also known as: **Special**

Special leave is a built-in leave type in [Tempus](#tempus) for reasons such as a wedding, a birth, a move or the death of a relative.
Each special leave carries its reason, is booked over a date range, and counts toward the same taken-leave total as legal holiday.

> Not to be confused with: [Custom holiday](#custom-holiday)

### Public holiday

A public holiday is a non-working day a country designates, with a name, date, full or half day duration and pay percentage.
Cockpit fetches public holidays for each country daily, and admins add one by hand or remove one from their calendars.
A public holiday lowers the expected hours and does not count as an absence day.

> Not to be confused with: [Custom holiday](#custom-holiday)

### Custom holiday

> Also known as: **Company holiday**

A custom holiday is a non-working day that admins add for one company in [Tempus](#tempus), apart from public holidays.
It shows on the calendar for all of that company's employees and credits each active employee's balance one day.

> Not to be confused with: [Special leave](#special-leave), [Public holiday](#public-holiday)

### Compensatory balance

> Also known as: **compensatory leave**, **compensatory days**

The compensatory balance is an employee's overtime balance in Tempus, which grows when an overtime decision uses **Add to balance**.
**Convert to absence** turns whole days of it into absence days that count toward [rights](#rights).
A conversion cannot be undone, and the balance drops by the same hours.

> Not to be confused with: [Overtime](#overtime)

### Overtime

Overtime is the time an employee works beyond the [work shift](#work-shift)'s expected hours, counted per completed day.
Public holidays, custom holidays and accepted absences lower the expected hours, and a business day short of hours counts as negative overtime.
A company policy can decide overtime automatically, and overtime can be converted to holidays.

### Overtime period

An overtime period is a company's date range of at least 14 days, for which each employee gets at most one [overtime decision](#overtime-decision).
Admins create periods in Cockpit by hand or with **Generate periods**, once the company switches them on.
Each night Tempus moves periods through their statuses, and an admin locks a finished period read-only.

### Overtime decision

An overtime decision is the choice of what happens to an employee's overtime at the end of an [overtime period](#overtime-period).
Employees choose to pay the hours out, add them to their balance or split them, unless a preference, a company rule or human resources decides.
The employee cannot change a decision once it is processed.

### Lunch time

> Also known as: **Break**, **Lunch**

Lunch time is time an employee spends on a status flagged **Add to lunch time**, tracked apart from worked time.
Time on a status counts as worked only if it is flagged **Payable**.
When the work shift has the lunch penalty on, a day over 6 hours worked with under 30 minutes of lunch adds the shortfall to expected time.

### Contract

A contract is a Tempus record that links one [employee](#employee) to one [company](#company), with dates, job title and expected weekly hours.
Expected weekly hours, against the company's full-time hours, set the employee's leave entitlement.
A new contract changes the hours from its start date, and its compensatory balance is the opening overtime balance.

### Employee

An employee is the Tempus record of a person, with name, birthdate and an employee number (the **Matricule** field), created for a [user](#user) account.
An employee gets a [company](#company) and [department](#department) through a [contract](#contract), and can hold several contracts.
Admins add employees in Cockpit with **Onboard new employee**, and the record stays after the user link is removed.

> Not to be confused with: [User](#user)

### Department

A department is a Tempus unit, shared by the companies of a PBX, in which a [contract](#contract) can place an employee.
Admins can set rules on a department for all its employees.
An [approval chain](#approval-chain) can target a department, so its employees' requests go to that chain's approvers.

### Company

A company is a Tempus record of a registered organization in a PBX, with legal information and employment settings.
It sets full-time hours per week, yearly paid leave days, home office limits and overtime settings.
Employees belong to a company through their [contract](#contract), and one PBX can have several companies.

> Not to be confused with: [PBX](#pbx)

### Transaction

A transaction is one credit or debit of hours on an employee's balance in [Tempus](#tempus).
Leave bookings and balance changes are stored as transactions, each with a status such as pending until approved.
Admins add one in **Employee report** or set a recurring transaction that creates one every month or year.

### Layout

A layout is a grid of status buttons that admins arrange in Cockpit and target at chosen apps and groups.
A user gets the active layout that targets the user's group, and everyone else gets the default.
A [tablet](#tablet) gets the layout assigned to it, and one layout stays the PBX default.

> Not to be confused with: [Status changer](#status-changer). The status changer is the set of status buttons in Voxbi Desktop, and a layout decides which buttons it shows.

### Badge

> Also known as: **NFC / RFID card**

A badge is a near-field communication (NFC) or radio-frequency identification (RFID) card that identifies a user when scanned on a Voxbi badge [tablet](#tablet).
Admins manage badges in Cockpit on the **Tablets** page, and a user can hold several.
An unknown badge scanned on a tablet waits as an inactive pending badge until an admin assigns a user, and an inactive badge is refused.

### Badge reader

A badge reader is a clock-in device whose events reach Tempus through the [DSK integration](#dsk-integration) in Cockpit.
Tempus records its clock-ins and clock-outs with the source **Badge reader (DSK)**, without the employee opening an app.

> Not to be confused with: [Tablet](#tablet). A tablet is the other badge device, which admins register in Cockpit.

### Tablet

> Also known as: **terminal**

A tablet is a clock-in device that admins register in Cockpit by its MAC (media access control) address, so employees can badge in to Tempus on it.
On an Android tablet with NFC, scanning an unknown badge creates a pending badge until an admin assigns it.
The tablet shows its assigned [layout](#layout), or the PBX default when it has none.

> Not to be confused with: [Badge reader](#badge-reader)

### Home office

Home office is a Tempus request to work from home for a day, which an [approval chain](#approval-chain) approver accepts or rejects.
A company turns it on with **Enable home office** and sets days per week and a yearly cap.
The weekly limit only flags a request, and a request for a day that is already booked, a public holiday or an absence day is refused.

### Home office balance

Home office balance is the number of home office days an employee has left this calendar year.
Only approved days count as taken; the allowance is the company's yearly cap, or the contract's **Home office balance** when set.
Employees see days taken and remaining in Voxbi Desktop under **Home office**, when the company turned home office on.

> Not to be confused with: [Home office](#home-office)

### Travel time

Travel time is extra payable minutes that an employee adds to a day as a [timepoint](#timepoint), counted toward overtime.
Admins allow it per employee with **Allow travel time**; one status must carry the **Travel time** flag.
It is refused for a future date or an approved absence day.
If Voxbi cannot place the minutes without overwriting time that already counts, it files them as a pending correction for a [validator](#validator) to place.

### Calendar

The calendar is a view of days and events in Voxbi Desktop and Cockpit: Tempus absences, home office days and public holidays, and in Voxbi Desktop also meetings and added calendars.
Voxbi Desktop shows the user's calendar, colleagues' calendars and meetings from a connected Microsoft Teams calendar.
Cockpit has an **Employee calendar**, where admins add absences and home office days, and a **Department calendar**.

### Salary declaration

> Also known as: **payroll export**, **Export to Salary.lu**

A salary declaration is a Tempus record of one employee's paid overtime for one [overtime period](#overtime-period), which Cockpit sends to [Salary.lu](#salarylu).
Paid overtime goes out as overtime hours up to 8 and cashpot hours above, with sick and accident leave, in whole hours only.
An admin with permission **Send salary declarations** sends it once the Salary.lu integration is active.

### Rest policy

> Also known as: **Remainder policy**

Rest policy is a Tempus setting for the overtime left after the preferred decision, with the values Add to balance and Drop.
Cockpit sets a company default named **Remainder policy**, and an employee's own preference wins over it.
Voxbi Desktop shows it in the overtime report and always saves the value Add to balance.

## Integrations

### Integration

An integration is a connection that admins set up in Cockpit between one PBX and an outside service.
Cockpit offers types such as Microsoft, Odoo and DSK, each with an **Active** switch except **API key**.
The **API key** type works the other way: it lets another system manage the PBX.

### Webhook

A webhook is an HTTP request that Voxbi sends to a URL an admin sets, to tell another system that something happened.
A **Webhook** step in a [call flow](#call-flow) calls its URL, waits up to 2.5 seconds, and lets the reply transfer the call or hang up.
Multicast actions, [phone number requests](#phone-number-request) and partners also use webhooks.

### API

> Also known as: **REST API (representational state transfer)**, **Cockpit API**

The API is the Cockpit interface that lets an outside application read a PBX's data, change objects and trigger actions without a person signing in.
Requests use JSON over HTTPS, at most 120 requests a minute per PBX by default.

### API key

An API key is a secret token owned by one PBX that lets an outside system call the Cockpit API.
Admins create keys in the PBX settings under **API keys and secrets** and give each key scopes that limit what it can read or change.
The [change log](#change-log) records an **Accessed** entry when someone shows or copies a key.

> Not to be confused with: [User provisioning](#user-provisioning). User provisioning uses its own key, which is not an API key.

### SCIM

SCIM (System for Cross-domain Identity Management) is an HTTP protocol for provisioning user identity data.
An [identity provider](#identity-provider) that speaks SCIM creates, updates and deactivates the users of a PBX, using the PBX's provisioning key.
Cockpit shows users created or changed through SCIM with the sync source Microsoft Entra.

> Not to be confused with: [User provisioning](#user-provisioning). User provisioning is a separate Voxbi API with its own URL.

### User provisioning

> Also known as: **user provisioning API**

User provisioning is a Cockpit API that receives the full list of people and creates, updates and removes users to match it.
Admins find its URL, key and allowed IP addresses on the PBX settings tab **User provisioning**, and Cockpit refuses requests from other addresses.
Cockpit locks the fields of a provisioned user and its extension.

> Not to be confused with: [SCIM](#scim), [Provisioning](#provisioning), [SSO (single sign-on)](#sso-single-sign-on)

### Identity provider

> Also known as: **IdP**

An identity provider is a service that proves who a user is at sign-in, set up in Cockpit as an [OpenID Connect](#openid-connect-oidc) service.
Admins set one per PBX on the PBX form, tab **Authentication**, and the sign-in screen offers it by name.
Admins map the provider's fields to user fields such as email, first name, last name and extension.

> Not to be confused with: [SSO](#sso-single-sign-on)

### SSO (single sign-on)

> Also known as: **Single sign-on (SSO)**

SSO is a sign-in method that lets users sign in to Cockpit with a Microsoft or [OpenID Connect](#openid-connect-oidc) company account, not a password.
Admins turn it on per PBX with **SSO sign-in**, and **Force SSO sign-in on Cockpit** turns password sign-in off.
With **SSO provisioning** on, Cockpit creates an account for a first-time SSO user.

### OpenID Connect (OIDC)

> Also known as: **OIDC**, **SSO with OpenID Connect**

OpenID Connect (OIDC) is a standard that lets an application verify a user's identity from a sign-in at the user's provider.
Admins choose **OpenID Connect** as the SSO type in the PBX settings and map the provider's user details to fields such as email and extension.
Voxbi offers no SAML (Security Assertion Markup Language) option for [SSO](#sso-single-sign-on).

### TAPI

> Also known as: **CTI (computer telephony integration)**

TAPI is Microsoft's telephony programming interface for Windows applications.
Admins add TAPI on the Cockpit **Integrations** page for [click-to-dial](#click-to-call) from Windows TAPI applications.
A PBX can have only one TAPI integration, and it takes effect only while active.

### Click-to-call

> Also known as: **click-to-dial**, **Phone links**

Click-to-call is a feature that starts a Voxbi call when a user clicks a phone number in another app.
In [Voxbi Desktop](#voxbi-desktop) the setting **Phone links** opens tel:, callto: and sip: links, and the Voxbi Desktop web app can open tel: links.
With several devices, the phone system rings them first and dials the number once one answers.

> Not to be confused with: [TAPI](#tapi). TAPI is one of the two Cockpit integrations for click-to-dial, for Windows applications.

### Contact sync

> Also known as: **contact syncing**, **Enable contact sync**

Contact sync is an integration that copies contacts between Cockpit and Microsoft 365 or Google Workspace.
Each provider has separate switches to send company contacts to users' accounts and to import users' contacts.
Google contacts sync every hour and stay private to the user they came from.

### Microsoft 365 integration

> Also known as: **Microsoft 365**

The Microsoft 365 integration is a Cockpit integration that connects a PBX to the organization's Microsoft 365 tenant once a Microsoft administrator approves it.
Its switches import users, send and import contacts, sync profile pictures, show Outlook meetings as a status and send Teams call notifications.
The Outlook calendar feature needs [Tempus](#tempus).

> Not to be confused with: [Microsoft Teams Direct Routing](#microsoft-teams-integration)

### Microsoft Teams integration

> Also known as: **Microsoft Teams Direct Routing**, **Direct Routing**

The Microsoft Teams integration is a Cockpit integration that links Teams to the PBX by Direct Routing, so users make and receive calls in Teams.
Admins enter the **Teams SBC Host** and **Teams SBC Port** (SBC means session border controller), and give each Teams user a **Microsoft Teams** twinning.
Teams rings with the user's other devices, calls from Teams follow the call flows, and Voxbi Desktop also requires this integration for Teams calendar meetings and **Event Notifications**.

### Microsoft Entra ID

> Also known as: **Entra ID**, **Azure Active Directory**

Microsoft Entra ID is the Microsoft directory from which Cockpit creates and updates users.
Admins use it for Microsoft sign-in, [SCIM](#scim) provisioning and for **Import users from Microsoft** on the Users list.
Cockpit gives users created through SCIM the sync source **Microsoft Entra**.

### Odoo integration

> Also known as: **Odoo**

The Odoo integration is a Cockpit integration that connects a PBX to an Odoo [CRM](#crm) for click-to-dial from Odoo.
When admins turn on the SIP sync, Odoo fetches the SIP settings of selected users from Cockpit.
In Voxbi Desktop, the **Odoo** switch, on by default, shows the caller's Odoo record in [Caller information](#caller-information).

> Not to be confused with: [Partner portal](#partner-portal). The Partner portal has a separate link to the distributor's own Odoo.

### Google Workspace calendar integration

> Also known as: **Google Workspace**

The Google Workspace calendar integration is a Cockpit integration that syncs meeting status, absences and contacts with Google.
Cockpit reads Google Calendar and gives a clocked-in user a meeting status while a calendar meeting runs.
Meeting status and absences need [Tempus](#tempus) on the PBX, and [contact sync](#contact-sync) does not.

### Famulor integration

> Also known as: **Famulor AI Assistant**, **Famulor**

The Famulor integration is a Cockpit integration that connects a PBX to an account at Famulor, an outside service for AI phone agents.
Each agent is listed under **Advanced assistants**, and an agent with an extension can be chosen in the call flow step **AI Integration**.
After a sync, Cockpit shows the calls Famulor handled, with transcripts and recordings.

### DSK integration

> Also known as: **DSK (Time & Attendance)**, **DSK**

The DSK integration is a Cockpit integration that brings time and attendance from DSK badge readers into [Tempus](#tempus).
Cockpit reads who is present in DSK every minute and writes a [timepoint](#timepoint) when a person's status changes.
DSK does not change a status set to **Ignore automatic switching**.

### Salary.lu

> Also known as: **SalaryLu**, **Salary.lu integration**

Salary.lu is a payroll platform that receives [Tempus](#tempus) time records through a Cockpit integration.
The integration sends the [salary declarations](#salary-declaration) of employees whose contract and work shift overlap the period and reads no payroll data back.
It works only on a PBX with Tempus, while the integration is active and its last check succeeded.

### CRM

A CRM (customer relationship management) system is software where a company stores its customers, their contact details and their history.
Voxbi connects to it through a Cockpit integration, either Odoo or the Voxbi CRM popup.
During a call, Voxbi Desktop shows the caller's name, company and CRM record in [Caller information](#caller-information).
With [phone links](#click-to-call) on in the native apps, clicking a phone number in a CRM dials it in Voxbi.

> Not to be confused with: [Odoo integration](#odoo-integration)

## Networks and standards

### SIP

> Also known as: **session initiation protocol**

SIP is the protocol that creates, changes and ends calls between devices and a phone system.
[SIP devices](#sip-device), [Voxbi Desktop](#voxbi-desktop) and [SIP carriers](#sip-carrier) set up calls with the Voxbi phone system over SIP.
SIP carries only signaling; audio travels over [RTP](#rtp-real-time-transport-protocol).

### DTMF (dual-tone multi-frequency)

DTMF is the signal a phone sends when a caller presses a digit key.
An [IVR](#ivr-interactive-voice-response) reads the digit to pick the option.
Admins set each [SIP carrier](#sip-carrier)'s DTMF mode to Auto, SIP Info, RFC4733 or Inband.

### VoIP (voice over IP)

> Also known as: **VoIP**

VoIP (voice over IP) is the carrying of call audio over an IP network instead of telephone lines.
The Voxbi phone system sets up calls with [SIP](#sip) and sends the audio separately as [RTP](#rtp-real-time-transport-protocol).

### PSTN (public switched telephone network)

> Also known as: **PSTN**

The PSTN (public switched telephone network) is the public telephone network that connects ordinary phone lines, each reached by its phone number.
Voxbi calls reach and leave the PSTN through a [SIP carrier](#sip-carrier).

### Channel

> Also known as: **Max channels**

A channel is one active incoming call from a [SIP carrier](#sip-carrier), and the phone system accepts at most 50 per added carrier.
Further incoming calls from that carrier are refused, and outgoing calls do not count.
The Cockpit field **Max channels** does not change the limit.

> Not to be confused with: [Concurrent calls](#concurrent-calls)

### Concurrent calls

Concurrent calls is a user permission in Cockpit that lets a second incoming call ring the user during a call.
With the permission off, the second caller hears busy, except for calls from a [queue](#queue).
In Voxbi Desktop, answering the second call puts the first on hold.

> Not to be confused with: [Channel](#channel)

### SIP registration

SIP registration is the message by which a phone or Voxbi Desktop tells the phone system where it can be reached.
A registration expires after a set interval, and Voxbi Desktop shows its state under **SIP registration**.
Without a current registration, the phone system cannot send calls to the device.

### Codec

> Also known as: **audio codec**

A codec is the method two devices use to encode speech into data and decode it back during a call.
The Voxbi phone system offers G.722 and G.711 A-law to [Voxbi Desktop](#voxbi-desktop) and carriers, plus Opus to [deskphones](#deskphone) and other SIP devices.
The two ends agree on shared codecs at call start.

### QoS (quality of service)

> Also known as: **QoS**

QoS (quality of service) is network handling that forwards voice data ahead of bulk data, because calls need low delay.
Voxbi provisions Yealink deskphones with fixed QoS values for audio and for call setup messages (signaling).

> Not to be confused with: [Voice VLAN](#voice-vlan). A voice VLAN is a separate virtual local area network (VLAN) that a deskphone's network port uses.

### Jitter

Jitter is the variation in arrival time of the audio packets of a call.
A jitter buffer at the receiving end smooths it and adds delay.
Voxbi Desktop shows jitter in milliseconds in **Last call details**.

> Not to be confused with: [Latency](#latency), [Packet loss](#packet-loss)

### Packet loss

Packet loss is the part of a call's audio packets that do not reach the other end.
Voxbi Desktop shows it in percent in **Last call details** and treats more than 2 percent as degraded.

> Not to be confused with: [Jitter](#jitter), [Latency](#latency)

### Latency

Latency is the one-way delay of call audio, from mouth to ear.
Recommendation G.114 of the International Telecommunication Union (ITU-T) finds delay below 150 ms transparent for most applications and advises not to exceed 400 ms.
Voxbi Desktop shows round-trip time, the delay there and back.

> Not to be confused with: [Jitter](#jitter)

### WebRTC

WebRTC is a set of protocols that lets browsers and apps run real-time audio and video calls.
[Voxbi Desktop](#voxbi-desktop) runs its calls over WebRTC and sets them up with [SIP](#sip) over a secure web connection.
For WebRTC calls the phone system offers G.722 and G.711 A-law.

### RTP (real-time transport protocol)

> Also known as: **RTP**

RTP (real-time transport protocol) is the protocol that carries real-time data, such as call audio and video, over IP networks.
[SIP](#sip) sets up the call, and in Voxbi the audio passes through the phone system as RTP.

### STUN (session traversal utilities for NAT)

STUN is a protocol that lets a device behind a router that uses network address translation (NAT) learn the public address others use to reach it.
Voxbi Desktop gives Voxbi's STUN server to every call and checks it under **STUN reachability**.
A slow or missing answer can cause one-way or no audio; users can then switch to Google's public STUN server.

### Voice VLAN

> Also known as: **VLAN phone**

A voice VLAN is a separate virtual local area network (VLAN) inside a local network that a deskphone's network port uses.
Admins set its number, 0 to 4095, in the **VLAN phone** field of a SIP device; a PBX default covers devices without one.
**VLAN PC** is a separate value for the phone's computer port.

> Not to be confused with: [QoS (quality of service)](#qos-quality-of-service). With QoS, network equipment forwards voice packets before bulk file transfers.

## Numbers and carrier services

### Toll-free number

> Also known as: **freephone number**

A toll-free number is a phone number that callers reach without paying call charges, a class of number in the ITU-T (International Telecommunication Union) numbering plan.
The Voxbi phone system handles it like any other number, and Cockpit has no number type field.
The user switch **Allow premium calls** covers premium-rate numbers.

> Not to be confused with: [Geographic number](#geographic-number), [National number](#national-number). A geographic number is tied to a specific city or region. A national number is the part of a number after the country code.

### Geographic number

A geographic number is a phone number tied to a specific city or region, unlike a mobile or toll-free number.
The Voxbi phone system handles it like any other number.
When admins order numbers in Cockpit, some countries also ask for a local area code.

> Not to be confused with: [National number](#national-number), [Toll-free number](#toll-free-number)

### National number

A national number is a phone number written without its country code.
The Voxbi phone system accepts incoming numbers in national form, with or without a leading 0.
Cockpit has a user switch **Allow national calls** for outgoing calls.

> Not to be confused with: [Geographic number](#geographic-number)

### Mobile number

A mobile number is a phone number for a cell phone, served by a mobile network instead of a landline.
In the Cockpit sign-up, the mobile number receives a six-digit SMS code, and Cockpit refuses a landline.
A mobile [twinning](#twinning) rings a user's mobile number with the extension.

### Geographic coverage

Geographic coverage is the set of places where new phone numbers can be ordered.
By default, the self-signup offers new numbers in Belgium, Luxembourg, Germany, France and Switzerland, a list separate from where Voxbi can be used.
In a country with no numbers to order, Cockpit tells the customer it cannot supply a new number.
