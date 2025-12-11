CSS :- 

- CSS stands for cascadding style sheet. 
- Basically css works for the designing/styling of our web pages. 
- CSS is not a programming language. it's a styling language. 
- syntax :- 
h1 {
    color : red;
}

- in the above example, 
    h1 -> selector 
    color -> properties
    red -> value of that properties. 

- there are 3 types of css are there.. 

a. Inline CSS :-
- we used inline css inside out HTML tag. 
- inline css have highest priority as compared with other type of css. 
- we can put our styling by creating a style attribite inside the tag. 

b. Internal CSS :- 
- we used internal css inside the head tag by creating <style> tag inside it.
- internal css used many cases for small codebase. 

c. External CSS :-

- we used external css by creating a separate css file and link that file in our html page. 
- we can link the external css file by <link> tag. 
- it is most commonly used because everyone wants to see clean code so all files have to be separated. 

selector in css :- 

- we used css selector for selecting an item/html element for the shake of designing. 
- there are 5 types of css selectors are there... 

1. ID Selector :- 

- ID selector is a type of selector that used for unique design. 
- it is denoted by "#".

2. Class Selector :- 

- Class selector is also a type of selector that used for similar design in multiple element. 
- it is denoted by "."


3. Group Selector :- 

- group selector is a type of selector that can used for design more than one element by creating a group. 

4. Universal selector :- 

- universal selector is a type opf selector that can used to design whole html element in one style (universially designed).
- it is denoted by "*"

5. Element selector :- 

- element selector is used to design one by one element. (by their tag name)


practice task :- 

1. create a simple div with an id "box". add some text content inside the div. set the background color to blue. 

2. create 3 headings with h1, h2 & h3 . give them all a class "heading" & set color of heading to "red". 

Properties in CSS :- 

1. color : red/green/black etc...
2. background-color : red/green etc...
3. text-align : center /left /right
4. text-decoration : underline/overline/line-through
5. font-weight : bold/bolder/normal/100/200 etc....
6. font-family : san-sarif/monospace etc...
7. line-height : 1/2/3/4 etc....
8. text-transform : uppercase/lowercase/capitalize etc...

BOX model in CSS :- 

- BOX model is used for properly placed the element in right direction. 
- it major all the size of that particular element and place them.
- there are 5 types of box-model elements are present, like...

1. height
2. width
3. padding (left/right/top/buttom)
4. margin (left/right/top/buttom)
5. border (border-radius)

practice task :- 

1. create a div with height and width of 100px. set its background-color to green & the border radius to 50%. 
2. create a heading centered on the page with all of it's text capitalized by default. 
3. set the font family of all the content in the document to "Times new roman". 
4. create one div inside another div. 
    - set it & text "outer" for the first one & "inner" for the second one. 
    - set the outer div text size to 25px & inner div text size to 10px

Display Property in CSS :- 

- we use display property to showcase our element in a proper form for display. 
- basically there are 4 types of display property are there like.. 

1. display-inline -> takes only the space required by the element.
2. display-block -> takes full space available in the width
3. display-inline-block -> similar to display inline. 
4. display-none -> to remove element from the document flow. 

Flex-Box in CSS :- 

- we can use flex-box to create one dimentional design in a single page. 
- flex-box haave some properties like... 

1. display: flex;
2. flex-direction : row/ row-reverse/ column/ column-reverse;
3. justify-content : center/ space-evenly/ space-between/ space-around;
4. align-item : center/top/buttom;
5. flex-wrap : wrap/ no-wrap;


