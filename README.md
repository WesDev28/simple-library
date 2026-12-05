# Simple-Library

A small book-tracking web app. Add books to a library, see them as cards, mark them as completed / on the to-read list, and remove the ones you don't want.

For [The Odin Project](https://www.theodinproject.com)


**Live demo:** <https://wesdev28.github.io/simple-library/>

## Features

- Add books with a title, author, page count, and read status
- Unique ID for each book via `crypto.randomUUID()`
- Toggle a book between completed and on the list
- Add-book form in a non-modal `<dialog>`, so it sits int he page instead of covering it
- Remove a book from the library, found by the unique ID stored in a `data-id` attribute on its card element


## Built with

- HTML
- Vanllia Javascript
- CSS (Grid and Flexbox)

## Skills Practiced

- Creating objects with a **constructor function** (`Book`) and storing them in an array
- Adding a shared method with **`Book.prototype`** (`toggleRead`)
- Keeping the data in the array seperate from the display, and re-rendering the cards from the array after every change
- **DOM manipulation**: creating, appending and replacing elements, and storing IDs in `data-*` attributes to link each cards to its book
- Using `<dialog>` for the first time, opening it with `show()` and closing it with `close()`, so the form sits in the page instead of blocking it like a modal
- Handling form submission with `event.preventDefault()` and rading values from the form, including a checkbox's `.checked`
- Layout with CSS grid, including positioning a dialog inside the grid