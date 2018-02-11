This project will be implemented with the following technologies:
* Vanilla JavaScript for overall structure
* jQuery for DOM munipulation and event handling
* D3.js for constructing each visualization component.
* Webpack to bundle and serve up the various scripts.

File structure:
* data/
* lib/
  ** entry.js: combined all the script in this folder and invoke them
  ** year.js: draw the year bar chart
  ** month.js: draw the month bar chart
  ** breed.js: draw the different breed sunbrust chart
  ** map.js (bonus): draw the track of breeder for pets
* application.css
* index.html