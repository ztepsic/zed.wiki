TextHelperExtension is the helper/extension class that contains methods that assist in working with text.  
Based on: <http://codeigniter.com/user_guide/helpers/text_helper.html>

### Syntax

public static class TextHelperExtension

### Elilipsis constants
	HTML_ELLIPSIS = "&hellip";
	CHAR_ELLIPSIS = "…";

***

## LimitWords

Truncates a string to the number of words specified and adds an sufix to the end of the truncated string. It preserves white space characters.Default sufix is CHAR_ELLIPSIS => "…".

### Syntax

    public static string LimitWords(
    	this string text,
    	int numberOfWords,
    	string sufix = CHAR_ELLIPSIS
    )

### Parameters

* `numberOfWirds (int)` - number of words
* `sufix (string)` - string which is added to the end of the truncated str. Default sufix is CHAR_ELLIPSIS.

### Return value

`string` - truncated string with sufix on the end of the truncated str

### Examples

    string text = "Here is a nice text string consisting of eleven words.";   
    string result = text.LimitWords(4);

**Returns:**

	Here is a nice…

***


## LimitCharacters

Truncates a string to the number of characters specified. It maintains the integrity of the word. Not counting characters used for the sufix. It removes white space characters. Default sufix is CHAR_ELLIPSIS => "…".

### Syntax

    public static string LimitCharacters(
    	this string text,
    	int numberOfCharacters,
    	string sufix = CHAR_ELLIPSIS
    )

### Parameters

- `numberOfCharacters (int)` - number of characters
- `sufix (string)` - string which is added to the end of the truncated str. Default sufix is CHAR_ELLIPSIS.


### Return value

`string` - truncated string with sufix on the end of the truncated str

### Examples

	string text = "Here is a nice text string consisting of eleven words.";
	string result = text.LimitCharacters(20);   

**Produces:**

	Here is a nice text…

***

## Ellipsize

This method will split string it at a defined maximum length and insert an ellipsis. By default CHAR_ELLIPSIS => "…" will be inserted.

### Syntax

	public static string Ellipsize(
    	this string str,
	    int maxLength,
	    decimal position,
    	string ellipsis = CHAR_ELLIPSIS
	)

### Parameters

- `maxLength (int)` - number of characters in the final string (max length of string)
- `position (decimal)` - position to split - where in the string the ellipsis should appear from 0 (left) to 1 (right). For example, a value of 1 will place the ellipsis at the right of the string, 0.5 in the middle and 0 at the left.
- `ellipsis (string)` - ellipsis sign - the kind of ellipsis. By default CHAR_ELLIPSIS will be inserted.

### Return value

`string` - Ellipsized string

### Examples

	var str = "this_string_is_entirely_too_long_and_might_break_my_design.jpg";
	var result = str.Ellipsize(32, 0.5);

**Produces:**

	this_string_is_e…ak_my_design.jpg

***

## WordWrap

Wraps a text to a given number of characters using a line break character. Not counting characters used for line break character.

### Syntax

	public static string WordWrap(
    	this string text,
	    int lineWidth,
    	LineBreak lineBreak = LineBreak.Unix,
	    bool splitWord = true
	)

### Parameters

- `lineWidth (int)` - The line lineWidth. The number of characters to wrap at.
- `lineBreak (LineBreak)` - The line is broken using the optional break parameter. Default is Unix line break.
- `splitWord (bool)` - If the splitWord is set to TRUE, the string is always wrapped at or before the specified lineWidth. So if you have a word that is larger than the given lineWidth, it is broken apart. Default is TRUE.

### Return value

`string` - Returns the given string wrapped at the specified column.

### Examples

	var str = "Here is a simple string of text that will help us demonstrate this function.";
	var result = str.WrapWord(25);

**Would produce:**

        Here is a simple string
        of text that will help us
        demonstrate this
        function.

***

## ToAscii

Translates accented foreign characters to ASCII equivalents, useful when non-English characters need to be used where only standard ASCII characters are safely used, for instance, in URLs.

### Syntax

	public static string ToAscii(
    	this string text
	)

### Parameters

### Return value

`string` - translated text with only ASCII characters

### Examples

	var str = "ÉĎĥ";
	var result = str.ToAscii();

**Would produce:**
	
	EDh

***

## ToSlug

Method generates human-readable lowercase string without white spaces. All special characters are removed or replaced to be ASCII compliant. For instance, accented characters are replaced by letters from the English alphabet, punctation marks are removed and spaces are replaced by dashes or underscores.

### Syntax

	public static string ToSlug(
	    this string text,
	    WordSeparator wordSeparator = WordSeparator.Dash
	)

### Parameters

- `wordSeparator (WordSeparator)` - replacement for white spaces. Default dash.

### Return value

`string` - human-readable lowercase string without white spaces

###Examples

	string text = "What's wrong with **CSS**?";
	string result = text.ToSlug(WordSeparator.Dash);

**Would produce:**

    whats-wrong-with-css
