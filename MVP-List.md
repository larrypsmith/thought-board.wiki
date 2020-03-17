# MVP List
Thought-Board is a website for users to create virtual thought organization boards.  A user can upload or link to an image, drop it onto their board, keep related notes on that image, and track that image/thought's relation to other images/thoughts.

### 1. New account creation, log in, log out
* users can sign up, log in, log out
* users can’t access or create boards without being logged in
* sign up/log in pages will be their own routes
* logged in users are directed to the user’s show page which will list their boards
* logging out will redirect users to home page

### 2. Create/Delete Boards
* logged in users can create a board from their user show page.
* users can delete boards that they made.
* users can invite other users to their board.
* users can navigate around the board using their mouse

### 3. Image Objects
* users can add image objects to boards they’re a part of by uploading from their device or using a link from the web.
* users can click and drag to move image objects around the board.
* users can click on an image object to open a modal that allows them to add notes, edit the notes/image/title, and delete the object.

### 4. Connections
* users can indicate that one image is connected to another.
* this indication should be represented by a colored string rendered between the two chosen images.
    * we will initially mark this connection by allowing users to add a colored border to the image, indicating a connection to other images with the same color border.
* this string should persist as the objects are move around the board.