Welcome to the Contact Trace wiki!

# Community Goals

## Privacy
Maintain anonymity of a person's activities and health history.

## Safety
Ensure everyone who is at risk of being infected is made aware of that risk.

## Health
Ensure timely notification of risk of infection.

# Design

## Privacy
Every app install is assigned a number that will be used to uniquely identify that person in the system. No other identifying information will be collected or stored.

### Issues with Decentralization
While storing all contact information on the person's phone would be better for ensuring privacy, it is an unmanageable system for a country of 300+ million people, and a world of 7+ billion people. Each time a contact trace would need to run, it would have be blasted out to every device and execute repeatedly on each device in order to recursively identify all potentially infected people. Since each device would not have the complete picture of contacts, the trace algorithm would have to run repeatedly as it received updates from other devices.

I have not done the math yet on feasibility of such a system, but my gut feeling is that it would exceed the capabilities of many people's phones.

## Safety

### Contact
Whenever someone comes into close proximity of another person, the contact is recorded. This will most likely use Bluetooth passive scanning to detect proximity.

### Infection
When someone is diagnosed with COVID-19, they will identify themselves as infected in the app, and provide the earliest date that they could have gotten the virus. If their doctor did not provide this information, then they should provide the earliest date that they felt ill. The system can hopefully infer their likely date of infection based on that information.

### Notification
When someone marks themselves as infected in the system, a contact trace will run and notify everyone who has come into contact with that person during the time that they may have been contagious. The system will filter out people who reported negative test results for the virus after they came into contact with the infected person.

Once notified, a person should self-quarantine until they can be tested for the virus. In the event that they have already been tested and cleared of infection, they must provide the date of the test to ensure that they have not been infected since the test.

The virus can spread through multiple people without them experiencing symptoms. Due to this fact, the contact trace algorithm will perform a recursive contact trace to identify all people who could have been infected by coming into contact with a person who came into contact with a person who came into contact with person..... who was positively diagnosed with the virus. The algorithm should also gradually reduce the time window based on the earliest time after contact that someone can become contagious.

## Health

### Notification
When someone who has marked themselves as infected comes into contact with someone who isn't, they will be notified immediately.