# How to Edit this Wiki as a repo?

## Clone the wiki repo:
This way we can make changes locally and commit them. Only changes in the master branch will be reflected on the web
`git clone https://github.com/IntegratedAlarmSystem-Group/ias.wiki`

Please note that this is NOT the project repo, it is just the wiki repo.

## Adding images to wiki pages:
The main advantage of this approach is the possibility to upload images (as well as other files) for the wiki.
Currently images are being hosted in an `img` directory inside the wiki repo.

In order to insert an images in a page of the repo just use the link relative to the `img` folder. E.g. to attach an image file `my_image.png` in the `img` folder, just use this link: `img/my_image.png`. That would be something like this: `![Name for the image](img/my_image.png)`.

See the GUI Architecture page for an example.
