JTabletPresenter was developed by Lukas Vögtle for a lecture on university, where the lecturer was unhappy with the quality of existing commercial products as presentation tools. Its aim is to make a simple way for the lecturer to write on a "whiteboard" using the digital pen and export the result as pdf to provide it to the students.

Later on, support for rendering PDFs and storing the annotations was added.
In addition an experimental feature for live streaming modifications was successfully tested in a lecture.


## Features ##
  * Draw directly on screen using a digital pen or mouse
  * Supports digital pen detection
  * Serialize current editing state in internal format to continue editing later
  * Undo-Redo (History)
  * Quick-Tool-Panel (large buttons for usage with digital pen)
  * Open and draw on PDFs
  * Serialize as PDF
  * Shortcuts
  * (experimental) Live stream to server

## Network streaming ##
The idea behind this is to allow a lecturer to draw on the screen and allow students to add notes on their private file. To allow this, the data on the lecturers screen is streamed to a server (write-only), that distributes the current state to its clients (read-only). It is possible at any time to connect to the server.

This feature is still experimental, but was tested on a lecture (about 20 hours of running), where it did never crash. If you plan to use this feature, please contact me directly.