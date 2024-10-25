# quarto-python



## Prototype

Open `index.html` in the folder `prototype`

## Usage

### Operating elements: 
Top control bar: 
- On the left-hand side, you can switch between the different pages by clicking on the corresponding heading (Home/Tutorial).
- On the right-hand side, you can switch between the languages by clicking on the corresponding language (German/English).
- At the top right is a magnifying glass symbol. If you click on it and enter something, you can search the website (i.e. all pages of this website) for the corresponding terms. 

Right sidebar:
- The right-hand sidebar allows you to navigate through the page and jump to the relevant heading when you click on it. 

Left sidebar:
- The left-hand sidebar allows you to navigate through the website and jump to the relevant heading when you click on it. 

### Individual pages: 
Homepage: 
- On this page you will find a description of what the website contains. 

Tutorial: 

- At the top of the page, the status of the Python interpreter is displayed. If ‘ready’ appears, it is fully loaded and you can start editing the page. 
- At the top of the page you will find an input field to enter your Groq API Key that is used to generate AI feedback for your code. 
- On the page you will find code blocks that are either editable or not 
    - Read-Only: This code block is only used to visualise code and cannot be changed. 
    - Editable: You can change this code block. To do this, simply click on a position in the block and write something in it or delete something. You can add a line with ‘enter’. 
- Buttons in the code block: 
    - RunCode: If you click on this button, the code in the corresponding block is executed. The output appears below the code block. 
    - Two arrows as a circle: If you click on this button, the corresponding code block is reset to its original state. Anything you may have changed will be deleted. 
    - Cache: If you click on this button, the content of the code block is placed in your cache, i.e. copied. You can use this to copy it to another document, for example. 
    - Feedback: If you click on this button, feedback on your code will be displayed below the code block. This comes from an AI and gives you feedback on any errors, strengths and possible improvements to the code. The feedback button is only available for editable blocks.  
    - AddCodeBlock: If you click on this button, a new code block is inserted below the corresponding code block. This is initially empty and you can write your own code in it and try it out.

### Execution of code: 
- You can click on 'RunCode' but also execute the entire code block with ‘Shift+Enter’. 
- If you click on a line in the code block, you can execute this line individually with ‘cltl+enter’.  

