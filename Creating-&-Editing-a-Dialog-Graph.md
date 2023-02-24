# Creating a New Node

To create a new node, you can click on the green plus symbol at the left of the menu bar. A new dialog node will then be created right under the menu bar and you can then drag it to whatever position you would like.

<img width="564" alt="Bildschirm­foto 2023-02-23 um 17 28 39" src="https://user-images.githubusercontent.com/6544636/220969278-9ce0ad3f-acef-4111-83ca-4842129d344c.png">

If you want to create a different type of node, you can click on the green arrow to the side of the plus button to choose the type of node that should be created.

<img width="464" alt="Bildschirm­foto 2023-02-23 um 17 33 05" src="https://user-images.githubusercontent.com/6544636/220970462-1fa076ef-936f-44ba-934a-f5631b8bdb58.png">

Alternatively, you can left-click on any empty part of the screen and choose `Add New Node`.

<img width="398" alt="Bildschirm­foto 2023-02-23 um 17 34 05" src="https://user-images.githubusercontent.com/6544636/220970699-a66091af-fb2f-44ed-bd4a-71c73ecf5874.png">

# Editing a Node

## Adding System Output

To specify what the system should output at a given node, you can double-click on the text "Add a new system message...". All nodes which output system text (dialog nodes, information nodes, and variable nodes) will start with this as the default system text.

<img width="807" alt="Bildschirm­foto 2023-02-23 um 17 42 12" src="https://user-images.githubusercontent.com/6544636/220973368-796fea82-0e2e-4c9a-ac38-a4d1b7d96c30.png">

To help find the field, it will turn yellow when you hover your mouse over it.

<img width="357" alt="Bildschirm­foto 2023-02-23 um 17 49 08" src="https://user-images.githubusercontent.com/6544636/220974400-82eeb10c-3fd1-4bb8-9a7c-e7aee82592af.png">

Double-clicking on this field will open a text editor which you can use to format how the system output should look.

The editor has an interface that should be familiar from other word processing programs like Microsoft word. Here you can add bullets, images, or links, as well as changing text size, colour, highlighting, weight, etc.

<img width="700" alt="Bildschirm­foto 2023-02-23 um 18 01 21" src="https://user-images.githubusercontent.com/6544636/220977527-12117c1b-e345-47a9-8749-df2846f596b0.png">


**Note:** To keep your changes, make sure you click on the save button. Clicking the **X** or clicking anywhere outside the editor will close the editor and discard your changes

## Adding User Responses
In order to add a new possible user response, you will have to change a node to edit mode. To do this, click on the pencil icon at the top right of the node (this will turn green if you hover over it)

<img width="351" alt="Bildschirm­foto 2023-02-23 um 18 11 57" src="https://user-images.githubusercontent.com/6544636/220980131-2d4c892a-f7bb-4238-b455-153d640186a3.png">

Once you enter edit mode, you will see the option to add new user responses

<img width="351" alt="Bildschirm­foto 2023-02-23 um 18 12 25" src="https://user-images.githubusercontent.com/6544636/220980247-07acbb47-3ab6-46f7-b740-f6741f2fdd45.png">

If you click on the blue button, a new user response will be created with the default text "Add a new user response..."

<img width="373" alt="Bildschirm­foto 2023-02-23 um 18 22 06" src="https://user-images.githubusercontent.com/6544636/220982506-67c29974-13a4-46ac-9708-5cb55901cac8.png">

## Editing User Responses

If you are in edit mode, user responses can be edited in much the same way as the system text. Double click on the user answer you wish to edit.

<img width="368" alt="Bildschirm­foto 2023-02-23 um 18 23 10" src="https://user-images.githubusercontent.com/6544636/220982746-163b8503-2c64-4402-b4bb-37cbcbe3f427.png">

This will open up a text field where you can define an example of what text the user could write

<img width="634" alt="Bildschirm­foto 2023-02-23 um 18 24 10" src="https://user-images.githubusercontent.com/6544636/220982986-c79eb4ff-bd1f-409b-9dd3-a1b1e5208160.png">

Since these possible answers are not displayed, you don't need to worry about formatting them.

**Note:** User responses can only be edited when a node is in edit mode. Otherwise, clicking on a user response will cause the view to jump to the connected node. This can help if you aren't sure which node is the follow-up node.

### Reordering Answers

While in edit mode, you can also change the order answers are displayed by clicking on the up or down arrow(s) next to an answer.
 
<img width="346" alt="Bildschirm­foto 2023-02-23 um 18 27 00" src="https://user-images.githubusercontent.com/6544636/220983759-cea4c05f-ba64-4ebc-b07e-d5accf85479b.png">

As follow up nodes are connected with the answer and no their position, they will also shift when the answers are moved. This can be useful if you want to reduce the number of overlapping connections.

**Note:** You can only rearrange the answers while in edit mode, and can only move them place up or down at a time.

## Defining a Variable Node

Like dialog nodes and information nodes, variable nodes are used to output some type of text to the user (in this case a question) and the first thing you generally will do is [define what exactly the system should say](https://github.com/DigitalPhonetics/diagraph/wiki/Creating-&-Editing-a-Dialog-Graph#adding-system-output).

Once you have done this, you will need to define what type of input you are expecting from the user and the name that should be used to save the user input for later. To do this you can click on the text in the purple box in the middle of the node. By default this will say "VAR_NAME" but once you have named your variable, it will display the name you have chosen.

<img width="413" alt="Bildschirm­foto 2023-02-24 um 11 49 52" src="https://user-images.githubusercontent.com/6544636/221160862-621f9389-98b0-477c-84db-041880865c0d.png">

When you open the variable editor window, you will be asked to first enter a name for your variable. This name must be all caps and not contain any spaces. The editor will not allow you to enter a name which does not comply. If you would like to use multiple words, you can consider replacing a space with a dash or underscore.

**Note:** *When referencing variables later (in logic nodes, variable update nodes, or with the template syntax) you will need to write them the exact same why you entered them into the variable node you used to create them (all caps; no spaces) or they will be processed as normal text.*

Then you will be asked to specify what type of response you expect from the user: text, number, or yes/no. This will be used by the dialog policy to make sure the user provides the right type of answer, e.g., not saying "blue" when asked what height they are. This will also be used by logic nodes and variable update nodes to make sure that only reasonable comparisons/mathematical operations are offered, e.g., not suggesting you divide "blue" by 2 or check to see if "yes" is greater than 5. 

<img width="612" alt="Bildschirm­foto 2023-02-24 um 11 54 34" src="https://user-images.githubusercontent.com/6544636/221161606-ca76d4cd-2d8c-4feb-b81d-7e14a5829d4f.png">


## Defining a Variable Update Node

To edit a variable update node, double click on the text box in the middle of the node. 

<img width="131" alt="Bildschirm­foto 2023-02-24 um 12 02 30" src="https://user-images.githubusercontent.com/6544636/221163297-41cae063-9eef-4b06-90d6-09042fd39637.png">

This will open up the variable update node edit window where you can choose between creating a new hidden node or updating an existing node's value

### Creating a New Variable

If you choose to create a new variable, you will first be prompted to choose a name for it. Although the value of the variable won't be based on user feedback, the same rules apply for naming a hidden variable as for any other type of variable. Once you've chosen a name, you will then need to define the type of data you plan to save in the variable. Hidden variables can only contain numbers or yes/no values.

<img width="615" alt="Bildschirm­foto 2023-02-24 um 12 04 07" src="https://user-images.githubusercontent.com/6544636/221163621-265accbf-8c49-47d3-b5fb-c6e7d1f073d8.png">

With the basic information defined, you are now ready to choose what value your variable can store. You can define it with a value, e..g, yes/no, a number, or the value of another existing variable. Do this by entering the value or variable name in the left field at the bottom of the node.

<img width="611" alt="Bildschirm­foto 2023-02-24 um 12 05 18" src="https://user-images.githubusercontent.com/6544636/221163882-c9d13e1d-a0b3-490c-aad2-3aa1aee4326b.png">

However, you can also use a hidden variable to store the result of an expression. To do this, first choose the left half of the expression by adding a value or variable, then choose what operator you want. In the example below we said this is a number variable so we have math operations available.

<img width="617" alt="Bildschirm­foto 2023-02-24 um 12 05 46" src="https://user-images.githubusercontent.com/6544636/221163957-c9644141-b66b-4b6a-8aa9-4208608c9b7c.png">

Finally, you can define the right side of the expression to be another value or variable. The dialog system will then evaluate your expression and store the answer in under the variable name you defined.

<img width="614" alt="Bildschirm­foto 2023-02-24 um 12 06 21" src="https://user-images.githubusercontent.com/6544636/221164077-b99425aa-248e-45ce-b503-c612c896de26.png">

### Updating a Variable's Value

To update a variable's value, you first need to select which variable you want to change. All variables that the editor finds will be displayed, to choose from.

<img width="618" alt="Bildschirm­foto 2023-02-24 um 12 06 43" src="https://user-images.githubusercontent.com/6544636/221164168-b9331c02-fc09-4b32-a5a4-4fe6abdf9c8d.png">

Once you've chose the variable, you then need to choose what the new value it should have will be. Like for defining a new variable, if you only add something to the left side, this means you are changing the value to either another the value of another existing variable, or to a new number or yes/no value.

<img width="613" alt="Bildschirm­foto 2023-02-24 um 12 08 33" src="https://user-images.githubusercontent.com/6544636/221164498-7a1a24a8-e1f3-4181-884c-d7a131f5197f.png">

However, you can also add an operator and an argument to the right side if you want to set the new value of the variable to be the result of an expression, e.g, if you want to say that your variable should be increased by 5 you could create something like the node shown below: 

<img width="612" alt="Bildschirm­foto 2023-02-24 um 12 28 04" src="https://user-images.githubusercontent.com/6544636/221168215-b9ef8a7f-cc72-4183-a612-79dc0f4b535e.png">

Don't forget to click save before closing


## Defining a Logic Node

To start editing a logic node, you first need to choose the variable on whose value you plan to branch your dialog. To specify the variable, you can double click on the orange outlined box at the top of the node.

<img width="146" alt="Bildschirm­foto 2023-02-24 um 12 29 30" src="https://user-images.githubusercontent.com/6544636/221168585-c36b75e2-7193-4bba-befd-5cfab96adb37.png">
<img width="146" alt="Bildschirm­foto 2023-02-24 um 12 32 41" src="https://user-images.githubusercontent.com/6544636/221169106-6a51eafe-8645-4225-a5f7-144cb7076482.png">

This will open a pop-up window where you can choose from a list of nodes found in the editor.

<img width="619" alt="Bildschirm­foto 2023-02-24 um 12 33 29" src="https://user-images.githubusercontent.com/6544636/221169234-b2451317-4f2f-4fa6-877c-38cee43e6139.png">

Don't forget to click save before closing.

Once you have added the variable, you can then start to define under which conditions you want to branch your dialog. To do this, click on the edit symbol at the top right of the logic node. 

<img width="177" alt="Bildschirm­foto 2023-02-24 um 12 36 17" src="https://user-images.githubusercontent.com/6544636/221169713-db3b9eca-d848-4541-8262-48a4f37238c6.png">

Then click on the blue button to add a new condition.

<img width="177" alt="Bildschirm­foto 2023-02-24 um 12 36 34" src="https://user-images.githubusercontent.com/6544636/221169775-c7f4f381-9e84-4c13-af82-7502cfdacb79.png">
<img width="262" alt="Bildschirm­foto 2023-02-24 um 12 36 55" src="https://user-images.githubusercontent.com/6544636/221169824-3ce90507-b415-461f-a09c-f4ed3de3c2a9.png">

If your variable contains a yes/no answer, the node will be auto-populated with the conditions "True" and "Else"

<img width="160" alt="Bildschirm­foto 2023-02-24 um 12 40 43" src="https://user-images.githubusercontent.com/6544636/221170606-e4d6b302-b01e-45f0-aeae-eaee8b149c6f.png">

Otherwise, once you've created a condition, you can edit it by double-clicking on it as long as you are still in edit mode. This will open up the condition editor window where you can define under which circumstances a branch in the dialog should be chosen.

<img width="613" alt="Bildschirm­foto 2023-02-24 um 12 41 16" src="https://user-images.githubusercontent.com/6544636/221170694-63a0ca92-d41f-4d6f-ac5d-7d3fbead01b4.png">

Depending on the type of variable you chose, different conditions will be available

<img width="617" alt="Bildschirm­foto 2023-02-24 um 12 41 45" src="https://user-images.githubusercontent.com/6544636/221170788-1963162f-209e-45fc-925e-1a9d05cb499f.png">
<img width="610" alt="Bildschirm­foto 2023-02-24 um 12 46 45" src="https://user-images.githubusercontent.com/6544636/221171694-1b856587-9711-47ae-b3c2-5a1017c0cf71.png">

Don't forget to click save before closing the condition editor.

# Connecting Nodes

Connecting nodes is as simple as clicking on the connection port on the right side of a node and dragging it to the connection port on the left side of the node you want to connect it to. 

<img width="823" alt="Bildschirm­foto 2023-02-24 um 12 56 53" src="https://user-images.githubusercontent.com/6544636/221173495-b0b85065-2174-43d1-b1a0-434dbb3c0d22.png">
<img width="853" alt="Bildschirm­foto 2023-02-24 um 12 51 46" src="https://user-images.githubusercontent.com/6544636/221172530-5c75c089-c747-455e-9d1f-9ac006046b5f.png">

**Note:** *While you can connect backward (from a node on the right of a view field  to a node farther left), you must always connect from the right port (exit side of the node) to the left port (entrance side of a node). It is not possible to connect anything to the right side of a node. It is only possible to connect from that side* 

# Deleting

If you accidentally create a node, answer/condition, or connection that you don't want, you can either user the undo button to reverse an action or use delete mode to remove the unwanted entity.

To enter delete mode, click on the trashcan icon in the menu bar. 

<img width="449" alt="Bildschirm­foto 2023-02-24 um 12 58 41" src="https://user-images.githubusercontent.com/6544636/221173790-1bf3f9c8-9dd4-496a-8f84-fedffeaf321b.png">

When delete mode is activated, the trashcan will turn red and anything you click on (nodes, edges, or answers/conditions) will be deleted.

<img width="452" alt="Bildschirm­foto 2023-02-24 um 13 00 55" src="https://user-images.githubusercontent.com/6544636/221174171-4fc9829b-af25-49f8-ba4e-a1a85738a775.png">

Once you have deleted something, delete mode will automatically be disabled.

To delete multiple entities at once see the [keyboard shortcuts page](https://github.com/DigitalPhonetics/diagraph/wiki/Keyboard-Shortcuts)
