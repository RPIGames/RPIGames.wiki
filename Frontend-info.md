### Current status
- [X] Lobby list
- [X] Lobby Creation
- [X] Lobby Info
- [ ] Chat page
- [ ] Timers page
- [ ] Scoreboard page
- [ ] Button page
- [ ] Homepage (making it actually presentable)
- [ ] More settings in settings page

### How to add dynamic frontend pages/elements
**If you are adding a new page:**
1. In src/templates folder, create a file called pageName.html. Don't add any boilerplate!
2. Make a template element and give it an id equal to pageName. 
3. Fill it with whatever content you like.
   - Note that the css class red-black-border can be used for the red black border around a div.
4. Do not put a script in the HTML! If this page will run js:
   1. in src, create a js file named pageName.ts.
   2. export a function (preferably called initializePageName) with any initialization code.
   3. in dynamicPages.ts, go to the function initializeNewPage. Create a case checking for "pageName", and have it run your initializePageName function. Make sure to import initializePageName into dynamicPages.ts.

**If you are adding a dynamic element, such as a modal, to an existing page:**
1. Go to the file called pageName.html, where pageName is the page you want to add content to. 
2. Make a template element and give it a unique, descriptive id. 
3. Fill it with whatever content you like.
4. Do not put a script in the HTML! If this requires js, put it in pageName.ts and call it accordingly (probably after your element is already on the page.... see next step).
5. To access this element in your js, without appending it, use the function `getPageContent(pageName,elementId)`.
   - Note that if your template contains multiple elements and you don't only want to return the first element, you need return the template itself using `getPageContent(pageName,elementId, true)`. 
6. To append this element to the html, use the function `setPageContent(pageName,parentElementId,elementId)`, where `parentElementId` is the element you want to put this element into.

## How to navigate to a frontend page
- In the JS: use the function setPageContent(pageName).
- With a button: Give the button the class pageChange. give it an attribute data-url="pageName". Here is an example button: `<button data-url="lobbyList" class="pageChange">Show lobby mode</button>
`
)
