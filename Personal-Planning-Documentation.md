# Some Notes on Development

* Use SQLite if you can to build stuff into either Azure or Android Studio (use Room here)
* Make sure you have your keys sorted out if you're building in SQLite. You can use your home program and upload to Azure for data storage and communication
* How do I link an offline SQLite database to an Azure Cosmos DB through to an app/barcode scanner? Maybe research this some more
* can store DB on the home server if needed rather than making it digital only- this might allow you to keep your original Excel format which you can merge with another CSV download of the LibraryThing catalogue, to at least get it started (although that document needs a lot of cleaning up)
* You'll need separate arrays for each library 'type'
* Maybe restructure the way you have the Azure DB arranged right now
* Do you need to use the Azure app builder or can you build another app from the ground up and link back??? Not relying on the Azure GUI might be more useful as would be using Kotlin rather than Java or anything else
* try to make your app adaptable and versatile
* see noteboard at home for planning ideas
* check other annotations in this wiki for more info on what each array should include

# The Physical Data

* Do you need to get some kind of barcode generator so you can label your items individually and scan?? 
* Do you need to buy a barcode scanner or can you build one?
* What about books with no pre-existing barcodes?
* Do you want to enter raw data or pull from an API where you can't find information?? You may need to research which API would be best for that kind of crawl

