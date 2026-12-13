# Flickr Photo Manager Utility

The Flickr Photo Manager Utility is my current personal project.  It's a SQLite / Python based project I have been building with the usage of Claude.AI. It takes advatage of the API protocols that Flickr has.

The purpose of the project is to allow me to make batch edits to the title, descriptons, and tags of my photos. This system is not built as a public system, but a personal system to reside on my personal computer. 


The inspiration for this project was to return to my photography hobby, which I had neglected. 


<ul>
<li><a href="https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/main/Function%20and%20Command%20lists.png">Function and Command lists.png</a> - This system is partially used with a broswser interface in a frame setting.  The left frame is the nagivation panel and the right frame is where the function pages run in.  At the beginning, the frames are nearly identical.  Both frames also have a listing of commands that can be used in PowerShell to run Python scripts.<p></p></li>
<li><a href="https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/main/Batch%20Editor%20Screen.png">Batch Editor Screen.png</a> - This is a screenshot of the browser interface, incorporating the frames. The Batch Editor's functionality is to be able to run a query against my localized database and then load the results into Flickr's Organzr. <p></p></li>
<li><a href="https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/main/Pulling%20Cdown%20Cthe%20Cgeotaging%20Cof%20Cphotos.png">Pulling down the geotaging of photos.png</a> - This is a sample of a Powershell screen using a Python script to download the most "recently" updated photos on Flickr. There is also a companion script download all the data.
<p>Areas of focus built and tweaked at the moment:</p>

<ul>  <ol>Albums</ol>
      <ol>Database</ol>
      <ol>EXIF</ol>
      <ol>Geotags</ol>
      <ol>Photos</ol>
      <ol>Tags</ol>
</ul>
<p></p>  
<li><a href="https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/main/Sample%20Cof%20Cthe%20CSQL%20CDatabase.png">Sample of the SQL Database.png</a> - Screenshot to givve the idea of what the backend looks like.  Using a SQL based backend will allow me to make batch edits in a shorter amount of time.<p></p></li>
<li><a href="https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/main/Sample%20Coutput%20Cof%20Creloading%20Calphabetized%20Ctags.png">Sample output of reloading alphabetized tags.png</a> - As part of the functionality I wanted for my system, was to alphabetize my tags. This screenshot is a text-based review of the changes compared to the tags being replaced. <p></p></li>
<li><a href="https://github.com/shawnlatta-lab/FlickrPhotoManagerUtility/blob/main/Single%20CPhoto%20CDetails%20CLookup%20CFunction.png">Single Photo Details Lookup Function.png</a> -  Picture is the purpose of loading data from a single photo into a text format.<p></p></li>
</ul>
