### Adding Fixes has become easier. Instead of using text editors, .json files and Travis, we've moved to a website-based solution. Join us via contact@airportediting.com and add fixes via navigation.airportediting.com! Always search if the fix you want to add is already added to avoid duplicate entries.


***


Required programs for this tutorial:
* text/code editor like Notepad++ or Brackets (used in this tutorial)
* GitHub Desktop

## Setup
Before beginning to add missing fixes, you will need to clone the navigation folder (folder's fork if you are new) anywhere on your computer.
![GitHub Desktop](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/7/f/7fc2067b5596fd52ca88fdbb378012f50306aeb6.png)

## Editing

Before you add missing fixes to the database, make sure to [create an issue](issues/new?title=Add%20appropriate%20title%20here&body=Insert%20a%20list%20of%20missing%20fixes%20here.).
Remember that our database uses the decimal coordinates system. If your source isn't using this system, use an online converter like [this one](http://www.latlong.net/degrees-minutes-seconds-to-decimal-degrees).

Afterwards, open the _fixes.json_ file in your text/code editor. As you may have recognised, the fixes are in alphabetical order.
Search for the fix (using command/ctrl + F) and make sure it isn't already there. 
If not, you can add it. Copy the code snippet below and paste it in the right spot (alphabetical order) of the file.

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

Once you're finished, go ahead and save the files. Come back to GitHub Desktop and include a small text of your changes. If you do major changes, like removing or adding a runway, mention it there.
Click on commit to master and hit sync. (create a Pull Request into InfiniteFlightAirportEditing/Navigation:master if you are working on a forked copy, if the changes have no errors and are accurate, we will merge it with our database)


![GitHub Desktop](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/e/3/e396c54b88f5e8a95c60a8626b2df8d9e0bfd129.png)

In Slack, GitHub Bot will post a message with your commit SHA. Copy it and include it when closing the issue on GitHub. 
A bot called Travis will verify your modifications based on various scripts and approve or reject it.

If your build passed, congratulations! You can now go ahead and close the issue on GitHub. Don’t forget to remove your assignment and all tags.

If your build failed, have a look at your code again. If you don’t find the issue by yourself, ask for help in Slack.

![Slack](https://cdn-enterprise.discourse.org/infinite_flight/uploads/default/original/3X/4/c/4c7611cf33a5b69b11ec204558940009606a49bf.png)