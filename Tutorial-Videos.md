Tutorial videos can be updated using the json file at `frontend/src/config/tutorials-manifest.json`.

The file uses the following structure:

- `id`: string
  - Some identifier that is unique amonst siblings. This will show up as a query in the URL
- `title`: string
  - The title
- `blurb?`: string
  - This will appear in the card
- `description?`: string
  - This will appear in its page
- `thumbnail?`: string
  - Will display an image if a URL is provided. Provided they are small, an option could be to push them into the repository and get the the image URL from GitHub
- `type`: 'item' | 'section'
  - *IMPORTANT* Tells the app if this is a leaf or a parent node
- if type is 'item'
  - `link`: string
    - A youtube embedable link. Please use the share -> URL function on youtube as the app will validate that it includes `youtu.be` in the URL
- if type is 'section'
  - `items`: (items | section)[]
    - List of subitems of the section. You may add sections until you don't want anymore.

In essence you can treat sections as folders and items as files.