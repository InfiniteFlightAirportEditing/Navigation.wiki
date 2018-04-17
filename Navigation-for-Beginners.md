# Navigation for beginners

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

![](blob:https://imgur.com/2f921ee0-55ae-493d-93d9-139fdfa13b5a)

7. Edit the files as per the data you'd like to edit.

- [details="ILS: Glideslope.json and LOC.json"]
[/details]
- [details="Fixes: Fixes.json"] 
[/details]
- Airways: Airways.json (editing paused for now)
- VOR/NDB: VOR.json or NDB.json (editing paused for now)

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

![](blob:https://imgur.com/4b9def92-8317-4d08-bc49-2d2baa4ed571)

If not approved, please wait for another editor to correct and suggest changes. Go to Step 6, and make the changes. Following the same steps.



***

Made by [@dushyants19](https://github.com/dushyants19), snippets of tutorial made by [@Adrien-Z](https://github.com/Adrien-Z) used. 

