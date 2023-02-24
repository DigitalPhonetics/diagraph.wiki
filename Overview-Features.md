# Search Panel
In addition to the mini-map, there are several additional features intended to help keep an overview of the graph and make managing/updating large graphs easier. Most of these features are located in the search panel.

To find them, you can click on the magnifying glass logo in the menu bar.

<img width="462" alt="Bildschirm­foto 2023-02-24 um 13 25 43" src="https://user-images.githubusercontent.com/6544636/221178565-e4700436-e741-40b8-be9c-f1adf6949ceb.png">

## Search
The first tab in the search panel is the search menu. Here you can enter any text you want in the search bar and a list of matching nodes with matching text will be displayed.

<img width="410" alt="Bildschirm­foto 2023-02-24 um 13 36 24" src="https://user-images.githubusercontent.com/6544636/221180542-a66cb716-b22c-425b-847d-ef2d05ce04af.png">

The search function uses fuzzy matching, so it will display nodes in order of relevance, starting with those with text that matches most closely.

**Note:** *Currently the search only looks through the system output for each node, this means that expected answers or logical conditions are not considered by the search*

Once you think you have found the node you are looking for, you can click on the search result to jump to that node.

<img width="1000" alt="Bildschirm­foto 2023-02-24 um 13 40 01" src="https://user-images.githubusercontent.com/6544636/221181202-ed731ade-c015-4c23-ba18-f26abcd729b7.png">


As long as you leave the search window open, you can jump between as many results as you like.

## Tags

Tags let you add labels to different parts of your graph. This can be helpful both to visually tell where a node belongs, as well as to provide a way to filter out nodes which aren't relative to you at any given time.

<img width="1313" alt="Bildschirm­foto 2023-02-24 um 13 47 54" src="https://user-images.githubusercontent.com/6544636/221182633-25d7ec56-d91f-4974-ace6-1856a7c13397.png">

### Adding/Removing Tags

All node types support adding tags. To add a tag, you first need to click on the edit symbol on the top right of the node. Once the node is in edit mode, you can click on the orange "tag" button. this will prompt you with a text field where you can either type to filter through the list of existing tags or add a new one.

<img width="400" alt="Bildschirm­foto 2023-02-24 um 13 50 08" src="https://user-images.githubusercontent.com/6544636/221183040-73dcafdc-e82c-4bba-818b-6582b7f0611a.png">
<img width="695" alt="Bildschirm­foto 2023-02-24 um 13 54 18" src="https://user-images.githubusercontent.com/6544636/221183799-c92fb836-7915-46a7-8ed0-7582eab548bf.png">

To delete a tag, you must also be in edit mode for the node. Here you will see an "x" at the right side of each tag. You can click here to remove the tag from the node. 

<img width="453" alt="Bildschirm­foto 2023-02-24 um 13 52 02" src="https://user-images.githubusercontent.com/6544636/221183393-0a13a172-88bc-417e-9d98-141200b75c82.png">

### Filtering By Tag

If you only want to work on part of the graph at a time, you can do this by filtering out nodes with/without a specific tag. To do this, navigate to the "Tags" tab in the search panel.

Here you will see a list of all of the tags in your graph. You can then toggle the visibility of specific tags or all tags in the graph together by clicking on the eye symbol next to a tag.

<img width="403" alt="Bildschirm­foto 2023-02-24 um 14 03 05" src="https://user-images.githubusercontent.com/6544636/221185421-a68b5791-aba1-487b-bff6-2eba5e43ba6b.png">

For tags which are currently not being shown, there will be a strike through the eye symbol next to them.

<img width="398" alt="Bildschirm­foto 2023-02-24 um 14 04 16" src="https://user-images.githubusercontent.com/6544636/221185641-e76c3f16-c14b-48d7-be03-433237f73be6.png">

If you close the tag overview while tags are still hidden, you will receive a warning, if it was intentional, you can ignore it, but if not, you can click on the button at the bottom to show all tags again.

<img width="475" alt="Bildschirm­foto 2023-02-24 um 14 05 24" src="https://user-images.githubusercontent.com/6544636/221185864-5a856bbd-2e21-4d14-8809-f05809013444.png">

### Deleting Tags

If you no longer wish to include a tag in the graph, you can also delete it from the "Tags" tab in the search panel. Simply click on the trashcan symbol next to a tag and it will be removed from all nodes in the graph and deleted out of the database.

<img width="394" alt="Bildschirm­foto 2023-02-24 um 14 07 21" src="https://user-images.githubusercontent.com/6544636/221186218-2d35b695-9a7f-430c-b36b-954d09c2905b.png">

## Table Upload

To help reduce the number of nodes needed to provide answers to similar questions, you can also upload a table where all of the possible user inputs are given in one column and the corresponding output is given in a second. To do this, open the search panel and navigate to the "Tables" tab. Here you can upload a table in .csv format.

<img width="392" alt="Bildschirm­foto 2023-02-24 um 14 07 48" src="https://user-images.githubusercontent.com/6544636/221186304-7fed6da3-416f-4d45-88e8-993b0a62d83d.png">

TODO

## Link View

As links often need to be updated more than other forms of data, you can also view all links that you have in the "Links" tab of the search panel. Here links are listed in alphabetical order based on what you entered as the link title. Similar to the search tab, clicking on an entry will take you to the node in the graph containing that link.

<img width="1000" alt="Bildschirm­foto 2023-02-24 um 14 18 54" src="https://user-images.githubusercontent.com/6544636/221188385-6481d45a-83c9-4aad-a65f-e9f9b0b2fd60.png">

