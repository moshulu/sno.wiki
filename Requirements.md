# SCOPE OF THE WORK
Sno shall allow for easy mobile control of NeoPixel light strips without direct internet connectivity and provide lightweight weatherproof mounting on a snowboard with weatherproof wiring and control box.

# Functional Requirements
1. The system shall use NeoPixel light strips
2. The system shall use a Raspberry Pi (no specific board)
3. The system shall be headless
4. The lights shall be controlled without internet connectivity
5. The lightstrips shall be controlled by an Android mobile application
6. The lightstrips shall be controlled by an iOS mobile application
7. The lightstrips shall be controlled by a web application
8. The system shall track speed on iOS application and Android application
9. The system shall track routes on iOS application and Android application
10. The system shall have basic color changing on web application
11. The system shall have advanced color changing on Android and iOS application
12. The system shall provide the user with instructions on how to setup the snowboard
13. The system shall be weatherproof
14. The system shall have "lightweight" software
15. The system shall be physically lightweight
16. The system shall provide resources to update the raspberry pi's web application/available light sequences in a user-friendly way
17. The system shall provide updates to the iOS and Android application

# Nonfunctional Requirements
1. The system shall have a formally defined, responsive UI.
2. When a request is sent to command the light strip(s), it shall be no longer than 500ms.
3. The system shall last 2+ hours on battery power alone (mobile phone and raspberry pi with lights on).
4. The user will be able to turn on a light sequence within 10s of using the application/web application
5. The system shall provide ports to add more light strips to, should the need arise