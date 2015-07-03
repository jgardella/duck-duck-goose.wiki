# Using Duck Duck Goose

Duck Duck Goose is a fairly simple application, and should hopefully be intuitive enough to figure out for yourself. Following is a short guide on how to use Duck Duck Goose to track your club's membership.

## Event Types

The first thing you should figure out, before even starting Duck Duck Goose, is what different types of events your club tracks attendance for. Check your club constitution to see the requirements for active membership. For example, SGDC's constitution states that **a member is considered active if he has attended 2 of the last 4 meetings and 1 of the last 3 events.** SGDC tracks membership for **meetings** and **events**.

### Create Folder Structure

Now that you know the different event types your club has, you should create a folder somewhere on your computer for your club's attendance sheets, and then create a folder for each event type within that folder. For example, SGDC's folder structure might look something like this:

- sgdc
  - meetings
  - events

This will allow Duck Duck Goose to be able to differentiate between different event types.

### Download Attendance Sheets

Go to your club's page on [Duck Sync](https://orgsync.com/home/520), and for each event download the attendance sheet (a `.xlsx` file) and place it in the appropriate event type folder.

## Configure Duck Duck Goose

Now, start Duck Duck Goose by running the Duck Duck Goose jar file. You should see a small window with some buttons on the bottom and a box with some text and a sad face in the middle.

For each event type, click the **Add Event Type** button to create a new Event Type in Duck Duck Goose. Click the **Browse** button for the created event type and select one of the event type folders you created previously. Then, enter the requirements defined in your club constitution for that event type.

You will notice that there are two different requirement types: ABSOLUTE and CONSECUTIVE. They are defined as follows, for _n out of m_:

- ABSOLUTE: in order to meet this requirement, a member must have attended at least _n_ of the last _m_ of this event type
- CONSECUTIVE: in order to meet this requirement, a member must have attended at least _n_ of the last _m_ of this event type, consecutively

Most likely, you will be using the ABSOLUTE requirement type.

Continuing with the SGDC example, Duck Duck Goose looks like this for SGDC:

![Duck Duck Goose filled out for SGDC](http://i.imgur.com/lCmDnmk.png)

With these event types filled out, and the attendance sheets placed in their directories, you can now click the **Evaluate** button, and you will see a popup listing your club's active and inactive members. You can press the **Export** button under each list to save the member list with pretty formatting to a text file.

## Importing and Exporting Configs

After setting up a DDG config for a club, you may want to save it so you don't have to configure it again. To do this, simply click the **Export** button after setting up the config, and you can save the configuration to a file. To import this config later, press the **Import** button and select the file. This is especially useful if you need to manage multiple clubs, as you can save a config file for each club.