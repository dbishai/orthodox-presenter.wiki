> This section contains information on how to submit content for Orthodox Presenter. All content is reviewed before it is approved. Please make certain that all the guidelines are closely followed to ensure that submitted content is approved in a timely manner.

# How to contribute

Orthodox Presenter prides itself on being and remaining Open Source. We want to keep it as easy as possible to contribute changes that increase and enhance its functionality. There are a few guidelines that we
need contributors to follow so that we can have a chance of keeping on
top of things and ensuring that things remain organized.

## What should I know before I get started?
**Orthodox Presenter and JSON**

Orthodox Presenter is intentionally very reusable. All of the content written is in JSON and each file is organized in a specific manner. To get a sense of how documents are organized, you can go to [docs](https://github.com/dbishai/orthodox-presenter/tree/dev/docs) and take a look at how the documents are arranged. 

Here is a list of some of the directories where documents should be placed:
* [/docs/hymns](https://github.com/dbishai/orthodox-presenter/tree/dev/docs/hymns) - The directory that contains items that are hymns (e.g. Hymn of Blessing, O King of Peace, Aspasmos) as well as doxologies.
* [/docs/prayers](https://github.com/dbishai/orthodox-presenter/tree/dev/docs/prayers) - The directory that contains items that are prayers (e.g. Prayer of Reconciliation, Anaphora, Thanksgiving Prayer) as well as prayer of the Agpeya (Book of Hours), litanies, and certain deacon responses.

As you will find, there are subdirectories within the two listed above that house the relevant content. 

**JSON Conventions**
There are a few conventions that we have put in place:
* The title of the document should be descriptive as possible without exceeding 20 characters.

Example
`litany_clergy.json`

* The naming scheme should go from narrow to broad.

Example
`anaphora_stbasil.json`


### Content Format
Orthodox Presenter strives to keep all documents uniform. Therefore we have put in place some specific guidelines regarding how the content should be written.

**The Coptic Font**


**The title**

All documents need to have a title. The title within the json file is the one that gets displayed in Orthodox Presenter. (It is different than the title of the json file itself).

**User roles**

This is where content is added. First, the user is defined. Then the text for each language is written. Writing text on multiple lines will display it as such in Orthodox Presenter





