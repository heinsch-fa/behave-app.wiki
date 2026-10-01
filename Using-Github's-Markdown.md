## Introduction
Markdown in Github is different from some of the other versions out there.<br>
_**Note:** They have removed most of the HTML code that used to work for security reasons._

Here are a few links to get you started. Information in _The Markdown Guide_ may not work for the Github wiki.
- [Github's Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet)
- [The Markdown Guide](https://www.markdownguide.org)
- For more detailed information and examples, visit these links.
   - [The Markdown Guide Basic Syntax](https://www.markdownguide.org/basic-syntax/)
   - [The Markdown Guide Extended Syntax](https://www.markdownguide.org/extended-syntax/)

## Tips and Tricks

### LINKS
To open a link in a new window, you _**must**_ click on the **Ctrl** key and then the link.

- To link to a **website**, use single brackets around a title, and with no spaces, use parentheses around the entire URL.

- To link to **another page in the wiki**, copy the page title. Then use double square brackets around the entire title with no spaces. If the title contains an image, it must be included.

- To link to **another section in the same page**, use the format for a website with single brackets to add a title and parentheses around the actual link. To make the link, you can either 
   1. create a link by adding a number sign to the beginning of the header, use only lower class letters, and replace any spaces with dashes. To view the Lists below, the link would be **LISTS** inside single brackets and **#lists** inside the parentheses. There should be no spaces.
   2. click **Preview** to preview the page and copy the link. You will need to trim the link to include only the page title and link, or it may link to the same page on a different site (e.g., draft).

* Finally, to link to a **specific section on another page**, add a title in single brackets and combine the page title and the section title in parentheses.
The link to the Behave<sup>7</sup> template page would 
Link to a section n the same page, the format is similar to a web link. add a title using single brackets. With no spaces, use parentheses around the link. 
You can create it to . add a number sign to the beginning, change the heading to small letters, and replace any spaces with a dash. 
- Or, click on **Preview**, right-click on the link, return to the **Write** window and paste it. 

---

### LINE BREAKS
If you want make sure each line of text
you enter is actually a separate line
and not a paragraph,
add a blank line in the middle.

Option 1.

If I want those three lines to show up as three lines...

I can extra line in between them.

But the spacing will also show up.

#### OR

If you want lines of text to show up without spaces, use the HTML break at the end of the line. <br>
The break is [< br >](https://www.w3schools.com/tags/tag_br.asp). Just remove the spaces between the angle brackets brackets and the letters. <br>
You do not need to add a break within an ordered or unordered list.

---

### WHEN DO I ADD A SPACE?
Sometimes you need to add a space between a character and a word, such as in the heading...<br>
Use one number sign  (#) and a space before Heading 1, two number signs (##) and a space before Heading 2, etc.<br>
A gray line is automatically added after a heading.

# Heading 1 (Title)
## Heading 2
###### Heading 6: There are six levels of headings.

---

### WHEN DO I NOT LEAVE A SPACE?
...And sometimes you don't, such as when you want to emphasize the text.<br>
- Use an underscore before and after a word for _Italics_.
- Use double asterisks before and after a word for **Bold** font.
- To use bold italics, use both of them, such as _ ** Bold Italics ** _ without the spaces.<br>
   - _**Bold Italics**_
- To highlight words, you can use the code for <mark>< mark > will start it and < / mark ></mark> will end it. Remove all spaces to make it work. The words will be highlighted with yellow.
- To `highlight words with gray`, use a [grave accent / backtick](https://en.wikipedia.org/wiki/Backtick) before and after the word or phrase without spaces. You can also add **`additional font changes`** around the grave accent.
- For a superscript, use the HTML code [< sup > to start and < /sup > to end](https://www.w3schools.com/tags/tag_sup.asp) without the spaces: **Behave<sup>7</sup>.**
- For a Subscript, use [< sub > to start and < /sub to end >](https://www.w3schools.com/tags/tag_sub.asp) without the spaces: **H<sub>2</sub>O.**

---

## LISTS
Github allows you to create both [ordered and unordered lists](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#lists). Lists can have up to 10 levels, but there are only three or four symbols used for unordered lists.

**Unordered Lists**
- Start the first level at the left. Use a -, *, or + to make it an unordered list. 
   - Using three characters seems to work well. Therefore...
   - Add three spaces before the second level and use - or * as above.
      - Add six spaces before the third level. Use - or * as above. 
         - Markdown will use a different icon for the first three levels.

**Ordered Lists**

For an ordered list, you can enter the numbers in any order and use any number. But the list must start with "1" and every number needs a period after it. If you check the code, you will see that I used the numbers in quotes to number my list.
1. First item number is "1"<br>
   a. To show a second level, use **three** spaces before the text.<br>
   b. It does not handle the alphabet well.<br>
   c. Add an HTML break after the each line, and the letters must be in alphabetical order.<br>
   1. Numbers work just fine, though.
   4. Use any number, and Markdown will fix it.
   - You can also mix ordered...
   - and unordered lists.
8. Second item number is "8"
20. Third item number is "20"
0. Fourth item number is "0"

A list can have 10 levels, but there are only four bullets that it rotates through.
1. First item<br>
   a. Add three spaces before the second level.<br>
   q. But remember to add the break and that Markdown will not correct letters.<br>
2. Second Item.
   1. indented numbers work just fine.
   2. and show up differently.
3. Third item.
   - You can also mix ordered...
   - and unordered lists. 

