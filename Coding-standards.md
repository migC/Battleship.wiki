The importance of coding standards.

* Improve readability by ensuring a “common look and feel” to the code regardless of how many people have worked on it.
* Improve understandability by ensuring that basic documentation is always present.
*Improve maintainability by improving the predictability of the code.

Since the battleship project needs to be converted into C# language, it is better to make a coding standard which fits with C#. There are few categories in coding standards.

	Naming conventions

* In short examples that do not include using directives, use namespace qualifications. If you know that a namespace is imported by default in a project, you do not have to fully qualify the names from that namespace. Qualified names can be broken after a dot (.)

	Layout conventions

Good layout uses formatting to emphasize the structure of your code and to make the code easier to read. Microsoft examples and samples conform to the following conventions:

* Use the default Code Editor settings.
* Write only one statement per line.
* Write only one declaration per line.
* If continuation lines are not indented automatically, indent them one tab stop (four spaces).
* Add at least one blank line between method definitions and property definitions.
* Use parentheses to make clauses in an expression apparent.

	Commenting conventions

* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) .
* Do not create formatted blocks of asterisks around comments.


	Language guidelines

* Use the + operator to concatenate short strings.
* To append strings in loops, especially when you are working with large amounts of text, use a StringBuilder object.
