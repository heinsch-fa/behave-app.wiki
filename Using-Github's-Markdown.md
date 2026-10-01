## Introduction
Markdown in Github is different from some of the other versions out there.<br>
_**Note:** They have removed most of the HTML code that used to work for security reasons._

Here are a few links to get you started.
- [Github's Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet)
- [The Markdown Guide](https://www.markdownguide.org)
- For more detailed information and examples, visit these links.
   - [The Markdown Guide Basic Syntax](https://www.markdownguide.org/basic-syntax/)
   - [The Markdown Guide Extended Syntax](https://www.markdownguide.org/extended-syntax/)

## Tips and Tricks

### LINKS
To link to a **website**, use single brackets around a title, and with no spaces, use parentheses around the entire URL.

To link to another page in the wiki, copy the page title. Then use double square brackets around the entire title with no spaces. If the title contains an image like those in the Behave<sup>7</sup> wiki, it must be included.

To link to another section in the same page, use the format for a website with single brackets to add a title and parentheses around the actual link. To make the link, you can either 
- create the link by adding a number sign to the beginning of the header, use only lower class letters, and replace any spaces with dashes. 

Finally, the link to a specific section on another page, add a title in single brackets and combine the page title and the section title in parentheses.
The link to the Behave<sup>7</sup> template page would b
Link to a section n the same page, the format is similar to a web link. add a title using single brackets. With no spaces, use parentheses around the link. 
You can create it to . add a number sign to the beginning, change the heading to small letters, and replace any spaces with a dash. 
- Or, click on **Preview**, right-click on the link, return to the **Write** window and paste it. 

To view the Lists, it would be [Lists](#lists), with "LISTS" inside single brackets and "#lists" inside the parentheses". There should be no spaces in the link.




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
- To highlight words, you can use the code for <mark>< mark > will start it and < / mark ></mark> will end it. Remove all spaces to make it work.
- For a superscript, use the HTML code [< sup > to start and < /sup > to end](https://www.w3schools.com/tags/tag_sup.asp) without the spaces: **Behave<sup>7</sup>.**
- For a Subscript, use [< sub > to start and < /sub to end >](https://www.w3schools.com/tags/tag_sub.asp) without the spaces: **H<sub>2</sub>O.**
---

## LISTS
You can have ordered lists using numbers and unordered lists using a dash. 

- Start the first level at the left. Use a - to make it an unordered list.
   - Add three spaces before the second level. Use a dash for every level.
      - Add six spaces before the third level. Markdown will use a different icon for each level.
         - Test

### FUN FACT: ORDERED LISTS

For an ordered list, you can enter the numbers in any order and use any number. But the list must start with "1" and every number needs a period after it. If you check the code, you will see that I used the numbers in quotes to number my list.
1. First item number is "1"<br>
   a. To show a second level, use **three** spaces before the text.<br>
   q. It does not handle the alphabet well. I had to add an HTML break here, and the letters need to be in order<br>
   1. Numbers work just fine, though.
   2. So, select them.
   - You can also mix ordered...
   - and unordered lists.
8. Second item number is "8"
20. Third item number is "20"
0. Fourth item number is "0"

An ordered list can have three levels; a bulleted list can have two.
1. First item
   a. Add three spaces before the second level.
   q. But remember that Markdown will not correct letters.
2. Second Item.
   1. indented numbers work just fine.
   2. and show up differently.
3. Third item.
   - You can also mix ordered...
   - and unordered lists. 

