# Definitions

* LibraryBookArray = {"id","ISBN", "genre", "publisher", "title", "author", "datePublished", "pages", "edition", "location", "status", "itemType", "itemSpec"}
* LibraryVinylArray = {"id","Barcode#", "genre", "publisher", "title", "band", "datePublished", "runtime", "tracks", "location", "status", "itemType", "itemSpec", "comments"}
* LibraryCDArray = {"id","Barcode#", "genre", "publisher", "title", "band", "datePublished", "runtime", "tracks", "location", "status", "itemType", "itemSpec", "comments"}
* LibraryWIPArray = {"id", "genre", "title", "author", "dateCompleted", "pages", "edition", "location", "status", "itemType", "itemSpec", "comments"}
* LibraryCassetteArray = {"id","Barcode#", "genre", "publisher", "title", "band", "datePublished", "runtime", "tracks", "location", "status", "itemType", "itemSpec", "commments"}
* LibraryMovieArray = {"id","Barcode#", "genre", "publisher", "title", "director", "datePublished", "runtime", "location", "status", "itemType", "itemSpec", "comments"}
* LibraryGameArray = {"id","Barcode#", "genre", "publisher", "title", "studio", "datePublished", "location", "status", "itemType", "itemSpec", "comments"}

## LibraryBookArray
* id = line number/entry number
* ISBN = the code on the barcode, unique identifier for each book
* genre = the genre of the book. Selections include: Fantasy, Young Adult, Adventure, Classics, Horror, Mystery, Drama, Chick-Lit, Plays, Poetry, Romance, Sci-Fi, Children's Books
* Publisher = who published the book
* title = title of the book, including series name and number
* author = who wrote the book. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* datePublished = when the book was published
* Pages = how many pages the item has
* edition = what edition of the book this is. 
* location = where is this book being stored. Selections include: Study, Sunroom, Bedroom
* status = Selections include: Read, Unread, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: Fiction, Non-Fiction, Reference
* comments = additional comments about the item

## LibraryVinylArray
* id = line number/entry number
* Barcode# = the code on the barcode, unique identifier for each item
* genre = the genre of the item. Selections include: Rock, Classical, Heavy Metal, Progressive, Baroque, Grunge, Punk 
* Publisher = who published the item
* title = title of the item, including disc count
* author = who wrote the item. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* datePublished = when the item was published
* runtime = how long the album is. List as total time if multiple discs.
* tracks = track listing
* location = where is this item being stored. Selections include: Study, Sunroom, Bedroom
* status = Selections include: Listened, Unlistened, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: 33 1/3 RPM (SP), 45 RPM (LP), 78 RPM (Rares)
* comments = additional comments about the item

## LibraryCDArray
* id = line number/entry number
* Barcode# = the code on the barcode, unique identifier for each item
* genre = the genre of the item. Selections include: Rock, Classical, Heavy Metal, Progressive, Baroque, Grunge, Punk 
* Publisher = who published the item
* title = title of the item, including disc count
* author = who wrote the item. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* datePublished = when the item was published
* runtime = how long the album is. List as total time if multiple discs.
* tracks = track listing
* location = where is this item being stored. Selections include: Study, Sunroom, Bedroom
* status = Selections include: Listened, Unlistened, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: Single, Album, Best Of, Compilation
* comments = additional comments about the item

## LibraryCassetteArray
* id = line number/entry number
* Barcode# = the code on the barcode, unique identifier for each item
* genre = the genre of the item. Selections include: Rock, Classical, Heavy Metal, Progressive, Baroque, Grunge, Punk 
* Publisher = who published the item
* title = title of the item, including tape count
* author = who wrote the item. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* datePublished = when the item was published
* runtime = how long the album is. List as total time if multiple tapes.
* tracks = track listing
* location = where is this item being stored. Selections include: Study, Sunroom, Bedroom
* status = Selections include: Listened, Unlistened, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: Single, Album, Best Of, Compilation
* comments = additional comments about the item

## LibraryWIPArray
* id = line number/entry number
* genre = the genre of the book. Selections include: Fantasy, Young Adult, Adventure, Classics, Mystery, Horror, Drama, Chick-Lit, Plays, Poetry, Romance, Sci-Fi, Children's Books
* title = title of the book, including series name and number
* author = who wrote the book. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* dateCompleted= when the book was completed
* Pages = how many pages the item has
* edition = what edition of the book this is. 
* location = where is this book being stored. Selections include: Study, Sunroom, Bedroom
* status = Selections include: Read, Unread, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: Fiction, Non-Fiction, Reference
* comments = additional comments about the item

## LibraryMovieArray 
* "id" = line number/entry number
* "Barcode#" = number on the barcode. Unique identifier for item 
* "genre" = genre of the movie. Selections include: Fantasy, Young Adult, Adventure, Classics, Horror, Mystery, Drama, Chick-Lit, Plays, Poetry, Romance, Sci-Fi, Children's
* "publisher" = who produced the film, what studio or person 
*"title" = title of the movie, including series name and number 
* "director" = who directed the film. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* "datePublished" = when was the film released
* "runtime" = how long the film goes for. If multiple parts exist, list as combined runtime 
* location = where is this item being stored. Selections include: Study, Sunroom, Bedroom, Living Room
* status = Selections include: Watched, Unwatched, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: DVD, Blu-Ray, VCD, Digital, VCR
* comments = additional comments about the item

## LibraryGameArray 
* "id" = line number/entry number
* "Barcode#" = number on the barcode. Unique identifier for item 
* "genre" = genre of the game. Selections include: Fantasy, Adventure, Horror, Sci-Fi, Mystery, Puzzle
* "publisher" = who produced the game, what studio or person 
* "title" = title of the game, including series name and number 
* "studio" = who made the game. If multiple authors, list as Combined. If none, list as Anonymous. Format is always (Surname, First Name)
* "datePublished" = when was the game released 
* location = where is this item being stored. Selections include: Study, Sunroom, Bedroom, Living Room
* status = Selections include: Played, Unplayed, To Donate, To Keep, On Loan
* itemType = what kind of item is this? Selections include: Xbox, Xbox360, Xbox One, Xbox X, PS1, PS2, PS3, PS4, digital, DS, 3DS, PC
* comments = additional comments about the item
