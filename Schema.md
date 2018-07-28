<p>Our schema header appears as such:<br>
<?xml version="1.0" encoding="UTF-8"?><br>
<cm:cthulhuMythos xmlns:mods="http://www.loc.gov/mods/v3"<br>
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"<br>
    xmlns:vra="http://www.vraweb.org/vracore4.htm"<br>
    xmlns:cm="https://github.com/lewca/Cthulhu-Mythos"<br>
    xmlns:dcterms="http://purl.org/dc/terms/"<br>
    xmlns:dc="http://purl.org/dc/elements/1.1/"<br>
    xsi:schemaLocation="https://github.com/lewca/Cthulhu-Mythos http://www.pitt.edu/~mkane/CthulhuMythos/Cthulhu-Mythos.xsd"></p>

<p>One of the challenges of this project was coming up with a schema that incorporated local vocabulary that would allow researchers and Lovecraft aficionado's to search the collection on their own terms. Our local vocabulary consists of two fields -- cursedObjects and oldsOnes. We included these two fields as they were necessary to aid users in searching our collection for relevant, and recognizable, information.</p> 
<p>MODS was the main standards we used to form valid metadata for the Cthulhu Mythos Collection. MODS gave us a good deal of freedom in describing the items in our collection. To see a full map of the MODS elements we used, see our Application Profile.</p>
<p>Incorporating DublinCore into our schema was necessary so metadata harvesters are able to assimilate our schema into their aggregated digital collections, which contain a myriad of items beyond those related to the Cthulhu Mythos. Why anyone would need information besides what our items contain is beyond me, but, as a rule, I don't judge other cults.</p>
<p>We did consider applying DarwinCore to our records to describe the fictional creatures present in the stories' mythology. Incorporating this schema in the future could help users more effectively search the collection on their own terms.</p>
<p>See below for the full version of the schema:</p>

[Link to full schema](https://pitt.app.box.com/file/306810869315)