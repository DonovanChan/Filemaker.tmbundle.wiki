This set of functionality allows you to work with FileMaker objects on the clipboard. You can extract, manipulate, generate and load clipboard data! The objects are read in the text editor as XML. The XML is called an fmxmlsnippet.

## Getting and Setting Snippets

There are two central commands for getting data from the clipboard and loading it to the clipboard:

<table>
	<tr><th>Shortcut</th><th>Name</th><th>Action</th></tr>
	<tr><td>⌘+Opt+B</td><td>Get Snippet From Clipboard</td><td>Opens FileMaker clipboard contents as new XML document</td></tr>
	<tr><td>⌘+B</td><td>Load Snippet to Clipboard</td><td>Loads current XML document to FileMaker's clipboard as snippet</td></tr>
</table>

Note, you must have the current XML document assigned to the FileMaker Clipboard language in order to use these shortcuts.

#### Alternative Methods

To get the clipboard contents, you can also run the application below. This is a very fast and convenient method. Store it in your dock, in your scripts menu... anywhere. I like to call it using Quicksilver.

[Get_Clipboard.zip](http://dl.dropbox.com/u/27269482/Get_Clipboard.zip)

### Example Workflow

Here's a very simple example of how a workflow might look:

1. Copy script steps in FileMaker
1. Switch to TextMate
1. Get snippet from clipboard using ⌘+Opt+B
1. Manipulate text
	* Change variable names
	* Change table occurrence names
	* Change function name
	* Add function parameter
1. Load the snippet to FileMaker's clipboard using ⌘+B
1. Switch to FileMaker
1. Paste in your new script steps