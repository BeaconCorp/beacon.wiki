### Splash

Simple splash screen with logo.

### Map / List of Beacons

There are two different view here: map and list

- Has button for "New Beacon"

- Map
    - The map is a map that is fixed to a max zoom of the max radius ( 5 miles? )
    - Displays all of the beacons in that radius on the map as icons
        - Different icon for group and individual
    - Can click on an icon to get to "Beacon Info" screen

- List
    - List of beacons
        - icon/color difference for individual vs. group
    - Can click on item in list to get to "Beacon Info"screen

### Beacon Info

A beacon can be from an individual or a group.  But an individual is always lighting the beacon.

- Both
    - Info about the individual who lit the beacon

- Individual
    - Displays topic(s)
    - Displays beacon info

- Group
    - Displays Group info
    - Displays beacon info

### Search Results

This should be the same look and feel of the "Map / List of Beacons" page, but only 
display the beacons that include the search topic.

Should have a search box on top of the page

### New Beacon

Takes in new information from the user, and the users location.

- Topics
    - List of hash tags, limited to n
- Brief description
    - Limited to 256 characters

User info that also needs to be included

- User UUID
- Lat/Lng

### View Group

This displays information about the group.  You can light a beacon for the group on this page if you have
the correct permissions ( creator or admin, but not participant ).

### New Group

Create a new group.

- Upload a picture
- Set a topic ( only one )
- Description

### View Group Beacons

- List of active group beacons

### Set Group Member Level

- Set the user level for a group
    - Can be 'creator', 'admin', or 'participant'.
    - Creator can not be changed.
    - Only admin or creator can change level.

### Profile

User info

- First
- Last
- Email
- Age
- Zipcode
- Bio
    - Limited to 256 characters

### App Settings

( notification settings and such )