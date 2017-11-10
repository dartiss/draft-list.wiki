The template parameter allows you to format the output by allowing you to specify how each line of output will display. A number of tags can be added, and you can mix these with HTML. The available tags are as follows...

* **%ul%** - Specifies this is an un-ordered list (i.e. bullet point output). This MUST be specified at the beginning of the template if it is to be used.
* **%ol%** - Specifies this is an ordered list (i.e. number output). This MUST be specified at the beginning of the template if it is to be used.
* **%icon%** - This is the icon that indicates a scheduled post.
* **%draft%** - This is the draft post details. This is the only **REQUIRED** tag.
* **%author%** - This is the name of the post author.
* **%author+link%** - This is the name of the post author with, where available, a link to their URL.
* **%words%** - The number of words in the draft post.
* **%chars%** - The number of characters (exc. spaces) in the draft post.
* **%chars+space%** - The number of characters (inc. spaces) in the draft post.
* **%created%** - The date/time the post was created.
* **%modified%** - The date/time the post was last modified.
* **%category%** - Shows the first category assigned to the post.
* **%categories%** - Shows all categories assigned to the post, comma separated.

If %ul% or %ol% are specified then all the appropriate list tags will be added to the output. If neither are used then it's assumed that line output will be controlled by yourself.