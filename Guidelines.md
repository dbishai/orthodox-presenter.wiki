> This section contains information on how to submit content for Orthodox Presenter. All content is reviewed before it is approved. Please make certain that all the guidelines are closely followed to ensure that submitted content is approved in a timely manner.

## Format
All Orthodox Presenter content whether saint doxologies, hymns, lectionary readings, and any other content is to be written in **JSON**. A text editor such as [Atom](https://atom.io/) can be used to to write and save these JSON files.

**Titling the .json file**

The title of the document should be descriptive enough for us to know what the written document pertains but concise enough, not containing too many characters. It should follow the format `typeofcontent_saint` or `litany_nameoflitany`

So for example, if you are writing the doxology or praxis response for St. Athansius it should be 
`doxology_stathansius.json` or `praxis_stathanasius.json`.

If you are writing the prayer of the absolution to the Son it should look something like `prayer_absolution_son.json`
If you would like further examples of how documents are named, please see the documents directory [here](https://github.com/dbishai/orthodox-presenter/tree/master/docs)


### Content Format
Orthodox Presenter strives to keep all documents uniform. Therefore we have put in place some specific guidelines regarding how the content should be written.

**The Coptic Font**

When writing content in Coptic, please use the CS New St. Athansius font which can be found and downloaded [here](https://github.com/dbishai/orthodox-presenter/blob/master/fonts/CS-New-Athanasius.ttf). We will only add documents that use this particular coptic font.

The easiest way to see how the documents are formatted is to look at [approved documentation and emulate after that](https://github.com/dbishai/orthodox-presenter/tree/dev/docs/prayers).

We will however go over some brief areas for clarification.

**The title**

All documents need to have a title. The title within the json file is the one that gets displayed in Orthodox Presenter. (It is different than the title of the json file itself).

![](https://github.com/AbanoubG/orthodox-presenter/blob/content-1/images/image1.png)


**User roles**

This is where content is added. First, the user is defined. Then the text for each language is written. Writing text on multiple lines will display it as such in Orthodox Presenter

![](https://github.com/AbanoubG/orthodox-presenter/blob/content-1/images/image3.png)

![](https://github.com/AbanoubG/orthodox-presenter/blob/content-1/images/image2.png)




