# Team Members
Christopher Garza

Chase Elander

Collier Watkins

## Github and Video
https://github.com/collier-watkins/DeafDoorbell

https://www.youtube.com/watch?v=_70rhQCcU9o

## Project Description
## Value Statement
The implementation of these components would serve to improve the overall communication in households that reduce unnecessary intrusion, particularly in deaf families that have a difficult time getting the attention of others. The aim is to have an easy "attention grabber" that can display messages and in return display an acknoledgement of it.

## Target Audience
As a home communication system that better grabs the attention of someone better than a handheld device, anyone could use the device for simple messages. However this system becomes particularly useful in the case of deaf and mute households for a straightforward message system.

## Concept 
The aim is to design a smart home system to facilitate speedy and concise communication among family members in a hearing-impaired home. Similar to an auditory-based intercom system, our design allows family members to notify each other for attention from anywhere in the house without opening private doors or interruption of activities. By utilizing a light-based notification schema, families can replace auditory knocking on doors, shouting people’s names, and violating privacy with visual intrusion while still getting the attention of any family member needed, hearing or deaf.

Users can access the UI via a number of methods including a locally hosted web page on any wifi connected device, a dedicated device running the interface, and future accessibility through other home automation devices via an API. We plan to develop this system using the cheapest possible components for adaptability in established non-smart homes. Future development with our interface can be made for modern, more expensive smart home devices.


## Design
The design of our system is divided into three primary components: the front end, back end and the hardware. This system’s user interface faces unique challenges because of the dynamic and flexible needs families have, including a necessary low-cost barrier of entry.

 RTENOTITLE

Some of the restrictions on this system design can be that the system can by visually not easily ignorable. However the layout and user experience is a simple and intuitive communication system. Another benefit to this system is that it is relatively cheap compared to similar more expensive products. This gives a low financial cost for entry, as for most families, price is a large deciding factor for disability services. Many smart-home automation devices currently are exclusively expensive to install across multiple rooms in most homes.

Visually non-obtrusive while being a not easily ignored visual medium.
Simple and intuitive communication schema that requires little literacy
Deaf people, especially deaf children, suffer from higher illiteracy rates than the average population.
A complex or language dependant medium would discourage use of the system and invite abuse via over-communication.
Not all members of the family may have their own mobile devices
This is most applicable to families with young children, though becoming less common.
Notifications must be customizable for families with unique needs.
Notification sending capability should not be restricted to stationary terminals, thus restricting users far away from any terminals from using the system.
We first came up with the following design, taking into account the current flow limitations in order to not damage any hardware components. When first testing out a simple LED, we ran into trouble in finding resistors to use, as resistors too high will have the LED too dim and deaf the purpose. However in the case of too low of a resistor, we noticed the hardware components get too hot from the very high current.

 RTENOTITLE

 RTENOTITLE


There are many possible solutions to the problem of frontend user experience. We believe our design provides the highest degree of flexibility possible while reducing expensive hardware costs for the family. The frontend system can be divided into two primary divisions: Notification Schema and User Interface

## Notification Schema
Though many visual mediums were considered including digital signage, colored notification lights, and simple mobile device notification, none were good candidates considering our set of restrictions. After consultation with our user family, it was decided that manipulation of the overhead lights in each room of the house provided the simplest and most complete solution while adhering to our restrictions the best. By using inexpensive wifi enabled relays in conjunction with traditional light switches, no expensive or proprietary product are required. Some disadvantages, however, include the single-bit nature of lights and the low information throughput they provide. Based on the above hardware choices, the most obvious schema to begin referencing is Morse Code. However, by nature Morse Code requires a certain level of literacy and study to master, so the complete syntax of Morse is outside the scope of this project. However, a simpler and more concise schema can utilize the famous dot and dash structure of Morse. Notifications can be classified by “intent”, a meaning associated with specific patterns of dots and dashes. We consulted our user family about intents they would find useful and were provided with two anecdotes and two initial intents to begin testing with.

### Anecdote #1
The family’s deaf daughter, Joy, occupies her own room as a normal child would. Other family members often need to make contact with Joy through her closed bedroom door, though the traditional solutions of knocking and speaking do not work. Because Joy does not have her own mobile phone, texting and other notifications are not a solution either. No family member wants to open the bedroom door, for risk of walking in on Joy when she needs privacy, like when changing clothes. At the moment, the family’s solution is to shine a flashlight beneath the door to get her attention, which is marginally successful at best. When Joy sees the light, she may initiate opening the door to prevent any awkward encounters.

### Anecdote #2
The kids share an upstairs shower in a bathroom with a lockable door. Oftentimes, Joy takes long showers in the evenings after dinner. One evening, a water leak sprang up behind the wall of the shower, as has occasionally happened in the past when using that shower. The rest of the family began to notice water dripping from the ceiling downstairs and immediately knew what the problem was, but could not contact Joy through the locked door to tell her to turn off the water. The usual visual attempts at contact did not work, picking the lock was not possible, and all other means of stopping the water flow failed. The family had to catch water in buckets until Joy ended her seemingly normal shower and later found out about the damage.

### Suggested Intents
After describing the above situations, the parents suggested two intents to begin our testing: “Emergency” and “Find Parents”. The Emergency intent is simple enough to assign meaning to; stop what you are doing immediately and meet in a common area for further communication. This meaning can apply to most common family emergencies including a house fire, medical emergency, or a simple water leak. The notification code assigned to “emergency” is also possibly the simplest to implement: repeated Morse dots in rapid succession at least five times. The “Find Parents” intent can be the beginning of a more complex scheme defined by the developers and the family. Similar to the “Emergency” intent, the simple nature of this message is intuitive, but incomplete in a more full semantical sense. While one could send a “find parents” notification to a specific room in the house, this expression is limited in both precision and scope.

We had some questions for the family about problems with the “find parents” intent. From the perspective of the notification recipient, is the location of the parents an issue? According to the family, based on the context, maybe or maybe not. Many houses are small enough to search quickly in a similar manner to a hearing person searching for someone shouting. It is important to note that the focus of the notification is on the person doing the notifying, a parent in this case. Should each member of the family have their own “find” intent? If each family member was assigned a dot/dash string, this could be a possibility. Is the location of the notification recipient important or always known? For example, if Joy was in a sibling’s room, and Joy’s room was sent the notification, she would not receive it and neglect to respond. Previous design considerations like RFID family member tracking and facial recognition were suggested as possible solutions, but were rejected by the family for being cumbersome, expensive, and somewhat creepy to implement. Therefore, this problem was accepted as a disadvantage of our simplicity-focused system for the time being.

After consulting with the family and discussing the "intent-based-model", we decided to revise our design to include an LCD screen to allow users to send custom, short, text-based messages to convey notification meaning. The following describes our design with this new model.

## Frontend Design

RTENOTITLE

RTENOTITLE

Our backend will function using a custom HTTP server implemented with Python andhosted on our Raspberry Pi. The User Interface (UI) wil exist as a locally hosted web application on a wifi-enabled Raspberry Pi. This interface can be accessed quickly and intuitively by any device with a web browser connected to the local network. This is advantageous in many ways:
* No complex installation of apps required
* No worries of cross-platform compatibility
* Both mobile devices and smart home embedded systems may access the hardware without interference.
* Users are not bound to stationary devices to send a notification
* Notification reception should be defined to and limited by location
* Mobile devices are not required to receive notifications, but may be required to send.
* Updates to the UI are immediate and always synchronized.
We’ve chosen the following technologies to build the frontend UI system:
* Python HTTP serving HTML and Javascript
* Open Source CSS libraries for a modern and intuitive look
## Hardware Design
Building a Pi based WiFi Access Port: The hardware used in this project will need to be compact and efficient in order to minimize the space the product will take up. The most important part of this will be the Raspberry Pi 3 provided and a USB WiFi (802.11b/g/n) Module with Antenna. This will allow any IoT device cable free by adding WiFi and have high reliability. Given the nature of this product, there will need to be multiple devices connected to a single server. To accomplish this, we will use a Sonoff WiFI Wireless Switch, which will allow multiple users with their devices to connect at once.

A server-client based system with 1 server Raspberry Pi connected to the front end software, and 2 Raspberry Pi's as the clients
Utilizing a wooden enclosure for both the LCD and  pieces and electrical components 
We can use the Raspberry Pi board to build a WiFi Access point
Chipset can be configured to provide AP functionality
Extending the WiFi coverage
The Pi will be more cost effective, but is less powerful than commercial products
Utilizing WiFi protocol (802.11i) or security protocol named WPA (WiFi Protected Access)
Once we have devices connected to the Raspberry Pi through WiFi, we will be using the GPIO pins and 220 ohm resistors to activate the LED light bulbs and a 1k Ohm current limiting resistor connecting directly to the Pi for protection.

As mentioned previously,when first testing out a simple LED, we ran into trouble in finding resistors to use, as resistors too high will have the LED too dim and deaf the purpose. However in the case of too low of a resistor, we noticed the hardware components get too hot from the very high current.

 RTENOTITLE

RTENOTITLE

The messaging component of our design consists of a 16x2 Character LCD screen, which has an integrated I2C connected on the back for ease of connectivity.

RTENOTITLE

RTENOTITLE

## Backend Design
Server to client device communication is handled via sockets with consistent open ports managed via Python scripts. Each client has a unique ID to allow for easy interfacing between the server and the clients. Ideally with continued development an interface to easily add additional morse code intents, as well as additional rooms would be implemented on a server side master interface.

For the purpose of our project, this system will be implemented simply, and without security protocols, which would be necessary in a commercial development. The client side of the interface will send periodic “heartbeat” packets to the server to ensure the liveability of the system. If the server does not receive a heartbeat from a switch in 2 maximum time delays of the signal, the server will send a reboot signal to the client side switch. If a heartbeat continues to not be heard, the server will report a failed switch to users. Key points: 

Both clients runs locally, the system should not require an internet connection to run, only local wireless network connection.
With a completely self-contained backend software stack written in Python and supported by universal sockets, this system is compatible with multiple types of Wifi netowrks including one powered by a standard home router, and A&M's tamulink-wpa network.

Sockets are asynchronous and operate on a send/response basis, making them ideal for this type of communication. However, managing socket communication with multiple clients and an HTTP web server with an unknown number of clients all in one script can be difficult. Below is a code snippit from the client device.

 RTENOTITLE

An example code-snippit for local wifi network socket setup



### Bill of Material
The total amount of materials purchased for this project.

16x2 Character LCD Screen	$19.98
Total	$19.98

### Image Catelog 
RTENOTITLE

RTENOTITLE

RTENOTITLE

RTENOTITLE

RTENOTITLE