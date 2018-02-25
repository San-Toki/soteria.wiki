# Background
In October 2017, the #MeToo movement entered the American public eye as millions of women shared their stories of sexual assault and violence. In turn, the hashtag highlighted the magnitude of the sexual assault and violence that women endure within their lifetimes; according to the [World Health Organization](http://www.who.int/mediacentre/factsheets/fs239/en/) (WHO):

* About 1 in 3 (35%) of women worldwide have experienced either physical and/or sexual intimate partner violence or non-partner sexual violence in their lifetime.
* Most of this violence is intimate partner violence. Worldwide, almost one third (30%) of women who have been in a relationship report that they have experienced some form of physical and/or sexual violence by their intimate partner in their lifetime.
* Globally, as many as 38% of murders of women are committed by a male intimate partner.

The [National Sexual Violence Resource Center](https://www.nsvrc.org/sites/default/files/publications_nsvrc_factsheet_media-packet_statistics-about-sexual-violence_0.pdf) corroborates on these statistics, claiming that “one in five women will be raped at one point in their lives.”

Further complicating these experiences is America’s culture of disregarding women’s disinterest to sexual advances and interpreting rejections for affirmations. Perhaps best representative of the complexity between male and female consent is the [January Aziz Ansari exposé](https://babe.net/2018/01/13/aziz-ansari-28355) -- at which point does a bad date night verge onto sexual assault? Moreover, how do we factor in female consent with the fact that men sometimes react violently to rejections? The frequency of violent rejection is difficult to determine because gender-based violence is vastly under-reported, but this [Mic](https://mic.com/articles/135394/14-women-were-brutally-attacked-for-rejecting-men-why-arent-we-talking-about-it#.uAU9y9XV4) article showcases known instances to the limelight.

# Objective
Given the proclivity of factors that hamper women’s safety, it’s unsurprising that women have reservations about meeting new people in a romantic context. The pressure is double-fold:

1. If she is not interested in the date, she must reject her date in a manner that does not result in violence.
2. If she is initially interested in the date, but later changes her mind, she must extract herself from the scenario in a way that is not open to misinterpretation and does not result in harm.
Our objective is to minimize these situations by creating mobile app called Soteria that women can use to remove themselves from these scenarios.

Note: Although the background and objective showcase scenarios from a cis-woman to cis-man relationships, we acknowledge this can be used in a variety of other non-cis-woman to non-cis-man relationships. In fact, according to the [National Coalition of Anti-Violence Programs](https://avp.org/wp-content/uploads/2017/04/ncavp_transhvfactsheet.pdf) (NCAVP), “transgender women were 1.8 times more likely to experience sexual violence when compared with other survivors.” *

# Features
## Overview
Soteria, an Android mobile app, provides its users the ability to schedule a phone call with a pre-recorded message. These pre-recorded messages can pose as work or family emergencies that users can utilize as an excuse to leave.

## MVP Features
For our MVP, we chose to develop a mobile application because it gives users easy and constant access so check-ins can be created on the way to a meeting or when a they have a moment to themself.

Furthermore, we chose to develop on the Android in particular because:

* **Market share.** Although in the US, Android and iOS share the market relatively evenly, when it comes to phones globally, Android captures about 80% - 90% of phone usage.
* **Economic diversity of users.** Because Android phones come at different price points, Android users typically have a wider variety of incomes. Per [comScore](https://www.comscore.com/Insights/Data-Mine/iPhone-Users-Earn-Higher-Income-Engage-More-on-Apps-than-Android-Users), “the median iPhone app user earns $85,000 per year, which is 40 percent more than the median Android phone user with an annual income of $61,000.” The lower income is crucial since “women in the lowest income bracket, with annual household incomes of less than $7,500, are sexually victimized at 3.7 times the rate of women with household incomes of $35,000 to $49,999, and at about six times the rate of women in the highest income bracket (households earning $75,000 or more annually)” ([New York Times](https://www.nytimes.com/2014/12/22/opinion/who-suffers-most-from-rape-and-sexual-assault-in-america.html)).

Soteria provides the following features:

1. Schedule a fake phone call to go off at a designated time. For example, a phone call is scheduled to ring at 7 PM EST.
2. Select a pre-recorded message to play when the user picks up the call. Soteria comes with three default pre-recorded messages: two family emergencies and one work emergency.
3. Configure which contacts to reach out to when Soteria detects there is an emergency.
4. When the call comes, users can: a. Answer the call, which plays the pre-recorded message. This also sends a text message to designated emergency contacts stating that the user might be in trouble. Any repeat calls no longer trigger. b. Reject the call. In this case, repeat calls continue to trigger. If a user accepts a call for any of the repeat calls, Soteria reaches out to emergency contacts. i. Note: Even if the user rejects a call, Soteria continues to follow up with repeat calls to accommodate use cases in which users want the call to appear as an emergency (hence, even if she rejects the call a few times, it continues to ring). c. Not pick up the call. In this case, repeat calls continue to trigger. Depending on the user’s settings, Soteria might or might not reach out to emergency contacts at the final repeat call.

## Future Improvements
Future Soteria improvements include:

1. GPS-based capabilities to let emergency contacts know where the user is when reaching out.
2. Ability for users to trigger calls automatically depending on different gestures. For example, if the power button is pressed three times in a row, a call automatically rings. This prevents the user from having to seek a private location to configure a call.
3. Override silent features on phone for call, ensuring that even if a phone is kept silent, the call from Soteria will be heard.
4. Support for when users are not in cell range. If Soteria detects the user’s mobile device is not in cell range, a simulated phone call rings instead. Furthermore, once network connectivity is reestablished, Soteria sends server request to message contacts.

## Workflows
### Registration Workflow
1. On the Play Store, the user downloads the Android app Soteria.
2. User accepts the permissions for app and opens it.
3. A prompt appears telling users to add the Soteria phone number to contacts. This will be the phone number consistently used to call users.
4. User sees Scheduled Check-Ins page.
5. User creates a new check-in and provides the following information: a. Check-in name b. Check-in time c. Meeting Information i. Location ii. Meeting time iii. Person the user is meeting d. Recording (default ones built in) e. Alert Contacts f. Number of repeat call attempts
### Check-In Call Workflow
1. Call rings at scheduled time.
2. If the user: a. Answers the call, the pre-recorded message is played and a text message stating that the user might be in trouble is sent to designated emergency contacts. Any repeat calls no longer trigger. b. Rejects the call, Soteria checks whether any repeat calls are left. If so, repeat step 1. If no repeat calls are left, Soteria reaches out to emergency contacts. c. Misses the call, Soteria checks whether any repeat calls are left. If so, repeat step 1. If no repeat calls are left, depending on the user’s settings and configurations, Soteria might or might not reach out to emergency contacts at the final repeat call.
# Development Plan
## Third Party Services
* Twilio, a third party service, will be used to initiate phone calls and send text messages to the user at their request. An account will be created for the project and an API key will be generated for use with their services.
* A public Github repository will be used for open-source version control. The Issues and Project section of Github will be used for project management and tracking.
* Google App Engine will be used to create an application server on the cloud. Staying within the Google ecosystem ensures smooth interfacing.
## Android
The application will be developed using Android Studio and written in Java. The application will require a few permissions which are listed in the table below along with the reason why. All user data will be stored locally on the user’s device. Stored information includes user settings, emergency contacts, and check-ins. This will eliminate the need for a centralized database. A background process will run on the user’s device which will send out a request to the server at the appropriate time.

### Android System Permission
* Contacts: User can select people to notify from contact list.
* Location: Location information will be included in warning message to emergency contact(s).
* Storage: Store user preferences and settings.

## Client Server Communication
A background process will run on the user’s device which will send out a request to the server at the appropriate time. The different request types can be seen in the table below. The server will process the request and send the appropriate message using the Twilio API.

### Client to Server Requests
* Scheduled check-in: Sends a phone call to the user at the specified time
* Warning: Sends a text message to emergency contact(s) if the user accepts a check-in call

# Development Schedule
## Setup and Preparation
### Week 1: Feb 08 - Feb 10

**Developers**
* Development environments will be set up. This includes downloading and installing the Android SDK, drivers, emulators, and Android Studio.

## Initialization
### Feb 10 - Feb 16

**Developers**
* An initial Android application and GitHub repository will be created. Android permissions will be added to the application and tested.
* Client to server interface will be designed.
* Server to Twilio API interface will be designed.
* A Google App Engine server will be created.

**Project & Content Manager**
* A Twilio account will be created and an API key will be generated.
* UI messages and UI components will be selected from the Material Design library.

## Development
### Feb 17 - 23

**Developers**
* Client to server connection will be created and tested.
* Server-side logging will be implemented.
* Initial Android application pages skeleton will be created with skeleton functions.
* Background process created with timers.

**Project & Content Manager**
* Premade content will be planned out. Realistic scenarios and scripts for recorded messages will be created.

## Feb 23 - Mar 01
**Developers**
* Server to Twilio API interface will be implemented and tested for phone calls and text messages using placeholder content.
* Client check-in and check-in creation user interfaces will be created including a datetime picker and contact selection modal.
**Project & Content Manager**
* Premade content creation will begin.

## Mar 02 - Mar 07
**Developers**
* Recordings and settings user interfaces will be implemented and tested.
* Integration testing will take place.
* End to end testing will take place.

**Project & Content Manager**
* Premade content creation will be completed and uploaded.
* Product Excellence and Submission

## Product Excellence and Submission
### Mar 08 - Mar 09
* Extra time for work overflow is allotted here.
* A bug-bash will take place toward the beginning of this period in which every member of the team uses the application as a user would and logs bugs.
* Bug fixes will be completed.
* Project is submitted as-is.

[# Wireframes](https://projects.invisionapp.com/share/8AFQKNBBPZF#/screens)