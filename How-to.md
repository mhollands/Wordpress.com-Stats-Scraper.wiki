#Welcome to the Wordpress.com-Stats-Scraper wiki!

##How to get your stats!
###Requirements
+ Python 2.7 (untested with Python 3) - https://wiki.python.org/moin/BeginnersGuide/Download
+ Google Chrome (You can probably also do this on Firefox)

###Let's do it
1. Go to your Wordpress.com blog stats page using Google Chrome.
![Visit your stats page](https://github.com/mhollands/Wordpress.com-Stats-Scraper/blob/master/Images/Stats-page.png)

2. Right-click anywhere and click "**Inspect**", the Elements panel with open up. Click "**Network**". Click "**XHR**". Then refresh the page. You should see a screen like this.
![Right click "Inspect", "Network", "XHR"](https://github.com/mhollands/Wordpress.com-Stats-Scraper/blob/master/Images/Inspect.png)

3. Find an entry that says "vists?...", right-click on it, "**copy**", "Copy as **cURL**".
![Find an entry that says "visists?...", right-click, "copy", "Copy as cURL"](https://github.com/mhollands/Wordpress.com-Stats-Scraper/blob/master/Images/CopyAscUrl.png)

4. Download and run the python script from this respository. It will ask you to paste what you just copied into the script. Then put in the dates between which you want to extract stats. **DO NOT GIVE ANYONE WHAT YOU JUST COPIED.**
![Run the python script](https://github.com/mhollands/Wordpress.com-Stats-Scraper/blob/master/Images/Python-Script.png)

5. There should now be a file _stats.csv_ in the same directory as the script containing the stats.