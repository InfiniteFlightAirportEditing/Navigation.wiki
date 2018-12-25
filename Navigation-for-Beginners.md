This wiki shows you how to edit Navigation using a forked copy.

### Programs Required

- [Github Desktop](https://desktop.github.com)
- Notepad or Notepad++

## Setup

1. Visit this URL: https://github.com/InfiniteFlightAirportEditing/Navigation and click the "Fork" button.

![](https://i.imgur.com/57ErVrd.png)

2. Click your username. This will create a forked copy of InfiniteFlightAirportEditing/Navigation to your account.

![](https://i.imgur.com/70BzhV0.png)

Wait.

![](https://i.imgur.com/sxrtlQa.png)

3. Once the repository has been forked to your account. copy the URL boxed to someplace safe, you will need it in the future. Click the Clone or Download and "Open in Desktop"

Give the necessary permissions and it should automatically open the github app.

![](https://i.imgur.com/JCPOZd2.png)

4. Clone the repository in to suitable directory of your choice.

![](https://i.imgur.com/UPOt8BI.png)

5. Wait! This will take a while depending on your internet connection. 

![](https://i.imgur.com/4URKoyx.png)

6. Go to the folder where the forked copy was cloned.

![](https://i.imgur.com/g90TCeK.png)

7. Edit the files as per the data you'd like to edit.

<details>
<summary>ILS: Glideslope.json and LOC.json</summary>

 ## Setup
Before beginning to edit ILS approaches, clone the airports and navigation folder (folder's fork if you are new) anywhere on your computer. In the airports' folder, select the development branch in order to have the latest version of all airports.
![GitHub Desktop](https://community.infinite-flight.com/uploads/default/original/3X/e/9/e913e0114bcb04187fe76d48693a76311bdd98f4.png)

## Editing
Before opening anything, make sure to click sync in the GitHub desktop app to avoid interfering with others.

Open WED and create a _Navigation Editing_ folder.
![WED](https://community.infinite-flight.com/uploads/default/original/3X/8/8/88845d047ae4784e1e48fac0f751c5fe6a0b50e9.png)

Open it up and import the desired airport. Go to _view_ and change from _meters_ to _feet_.
 
![WED](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/e/9/e9340bee3b71c973603f0f850dfe11e295056a78.png)

Open the _LOC.json_ and _Glideslope.json_ files in your text/code editor.
If your program supports working in split-view, do so.

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/2/4/241408790d883ac477548b10b1de9d9983c51c6e.png)

Search for the airport’s ICAO (use command/ctrl + F). In this tutorial, I’ll be editing MMGL. 
Please note there are no longer any duplicates thanks to Val's code. 

Go in your standard web browser and search for ILS charts for your assigned airport. If you don’t find any, feel free to ask in Slack.

Each runway which is ILS equipped should have a chart. On the chart, look for three things:
* Identifier
* Frequency
* Glideslope angle

![Charts](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/7/3/739d3b0f9d8c3ab5d061394422c19b3f2a5c81ca.png)
![Charts](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/4/d/4dfcd513926b060141364ac5c488865742db8d67.png)

Compare this data with the files. It is already correct most of the time, but if it’s not the case, correct it. While this data isn’t used in Infinite Flight yet, it may come in the future. The fields you would need to edit are “identifier”, “frequency” and “glideslope” Make sure the data is the same on both files.

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/0/d/0d84a13a9a8831a2e910172df3639465c0ca9b84.png)

Repeat this process for all ILS equipped runways.

Now, come back in WED and copy the elevation of the airport. Make sure it is indicated in feet.
 
![WED](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/f/7/f73139bcd059bc4965d2588a7ca130b71d76660e.png)

Paste that data in all “elevation” fields of the airport in the navigation files.

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/9/9/99db27ead5cf05786253c365c55f7e341881239f.png)

Afterwards, go back in WED and select the runway. Copy the heading. In this example, runway 10 has a heading of 114.14. To get the heading of the opposite side of the runway, simply add 180. In our example, we then get a heading of 294.14 for runway 28.

![WED](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/0/a/0a9d9133c7e5fddcc5c041a2186e9efe845fc727.png)

Switch back to your text/code editor. Paste the headings in their respective “bearing” fields as seen below.

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/d/1/d180b7785e89c209177d26ffbfe84aefc72b0e40.png)

Before we continue, let’s have a look at the “glideslope” field.
It is composed of two different things:
* The glideslope angle (mostly 3.00)
* The bearing without a dot

Replace the last six digits with the bearing without a dot.

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/b/b/bb951b808b13311092428e018f187b23ee2aab9c.png)

Now, open up your file explorer and search for the airport’s apt.dat file. 

![Finder](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/d/4/d4ebbf1a908cbd86294ee83121585c262a4d42b2.png)

Open the file in your text/file editor. At first, it might be a bit scary to see all that data. Luckily, we don’t need to inspect the whole file. 

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/3/b/3bd6f193bcaf08be0ec81b6367ff566cf70e4f39.png)

As seen above, we only need the coordinates of each runway. Replace the data of the navigation files with these from the apt.dat. Don’t forget to do that for all runways in both files (glideslope.json and LOC.json).
Here’s how it should like now:

![Brackets](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/e/e/ee88330b92d95dd3e08e64046c608049e4e1b540.png)

Now, go ahead and save the files.
</details>


***


<details>
<summary>Fixes: Fixes.json</summary>

## Editing

Before you add missing fixes to the database, make sure to [create an issue](https://github.com/InfiniteFlightAirportEditing/Navigation/issues/new).
Remember that our database uses the decimal coordinates system. If your source isn't using this system, use an online converter like [this one](http://www.latlong.net/degrees-minutes-seconds-to-decimal-degrees).

Open the file [_Generated_Fixes.dat_](https://github.com/InfiniteFlightAirportEditing/Navigation/blob/master/from_if/Generated_Fixes.dat) inside the folder _from_if_, search for the fix (using command/ctrl + F) and make sure it isn't already there. If not, you can add it. Afterwards, open the _fixes.json_ file in your text/code editor. Copy the code snippet below and paste it in the right spot (alphabetical order) of the file.

```json
  {
    "Latitude": 0.0,
    "Name": "00000",
    "Longitude": -10.0
  },
```

![Brackets](https://media.giphy.com/media/IrZptvqDlF3s4/giphy.gif)

Replace the three fields with accurate data.
Repeat these steps to add other fixes.

Once you're finished, go ahead and save the files.
</details>

***



Airways: Airways.json (editing paused for now)

***

VOR/NDB: VOR.json or NDB.json (editing paused for now)


Today I will be adding fix [ADPOP](http://opennav.com/waypoint/IN/ADPOP) over the Arabian Sea. 

![](https://i.imgur.com/nPkNmRg.png)

8. Open Github Desktop. The files you changed should appear under the "Changes" column.

![](https://i.imgur.com/aYanKf1.png)

Type a quick summary and paste the link of your source.

![](https://i.imgur.com/uaC1CVq.png) 

Hit commit to master and hit "Push Origin".

9. Remember the site I told you to save? It is time to open that up again. 

![](https://i.imgur.com/m5YsJnl.png)

"This branch is 1 commit ahead of InfiniteFlightAirportEditing:master." means the commit mentioned is the change we made to the files. (ADPOP in this case)

10. Hit Pull Request.

Make sure you are comparing like this. The base and head fork should be same as in the picture.

![](https://i.imgur.com/7M5uvoa.png)

The changes and commits you made should be visible.

Hit "Create Pull Request" and "Create Pull Request Again"

11. Tada! You are done.

Let's wait while Travis works on this to find any errors

![](https://i.imgur.com/XzenVLa.png)

Great Travis, just approved it!

![](https://i.imgur.com/iOfs0dr.png)

If not approved, please wait for another editor to correct and suggest changes. Go to Step 6, and make the changes. Following the same steps.



***

Made by [@dushyants19](https://github.com/dushyants19), snippets of tutorial made by [@Adrien-Z](https://github.com/Adrien-Z) used. 

