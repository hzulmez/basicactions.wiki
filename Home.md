# **BASIC ASSISTANT ACTIONS**

_Copyright (c) 2018 Google Inc. All rights reserved._

Basic Assistant Actions is a reference open-source project that demonstrates to Google OEM partners which Android Intents, Data, and Parameters the Assistant generates to fulfill user initiated actions though an Android device-resident application.

## Overview

Basic actions consist of actions that should already work on most devices. Basic actions use Android framework APIs and public Android intents. No private parameters or new framework APIs are required. These intents are issued by the Assistant to fulfill users' spoken requests. 

Basic Assistant Actions allows users to view basic action intent content and extra parameter. This intent is being sent to the Android system from Assistant while we give commands to the assistant with saying "Take a photo" , "Set an alarm" or some other basic actions defined below

### Applied basic actions
Applied basic actions can be implemented by including the corresponding intents and categories in the AndroidManifest.xml file. Some intents include data and extras.

Call (number or contact)

Set alarm (absolute and relative time)

Cancel alarm

Set timer (absolute and relative time)

Take a note

Take a picture (duration and camera selection)

Open a webpage

Show alarms

Show contacts

### Note: 
The Google Assistant makes a distinction between the command "Show" and the command "Open." The command "Show" displays information on the screen, within the Google Assistant interface when possible. The command "Open" searches for an app and launches the app if found.

For example, "Show my contacts" displays a list of contacts synced to a user's Google Account. "Open my contacts" tries to find an app named "Contacts" and launch that app.


Note: The Google Assistant makes a distinction between the command "Show" and the command "Open." The command "Show" displays information on the screen, within the Google Assistant interface when possible. The command "Open" searches for an app and launches the app if found.

For example, "Show my contacts" displays a list of contacts synced to a user's Google Account. "Open my contacts" tries to find an app named "Contacts" and launch that app.


### Call
User should be able to call someone by specifying a phone number or a contact name.

Intent:	android.intent.action.CALL
Category:	android.intent.category.DEFAULT
Data:	scheme="tel"
Received extra	Key: Url
Value: tel:6502530000

Example invocations	"Call 650-253-0000." "Call Larry Page."
Example received extra	Key: Url Value: tel:650-253-0000


## Launching Application

To see intent content, application doesnt have to be launched. 

- Close application
- Open Assistant or say "Ok Google"
- When assistant launched , say "Take a selfie"
- Basicactions (compiled Basic Assistant Actions) will start automatically 







# **Support**