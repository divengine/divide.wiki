# Editing Templates

Files ending in `.tpl` (and `.div`) are Div templates; untitled windows are treated as templates too.

## Highlighting that knows Div

Every construct of the language has its own colour: replacements and their modifiers (`{$x}`, `{^^title}`, `{html:body}`, `{$body:~25}`), loops and their item names, conditions, template variables and their JSON, includes, formulas, number and date formats, comments and documentation blocks, macros, ignored blocks… Div code nested inside other Div code is highlighted too, and the HTML between tags is coloured lightly so that the Div stays in front.

### Dialects

Div lets a template change its tags with `@_DIALECT = file.dialect`. divide reads the same property, loads the dialect and highlights, checks and completes with **your** tags. The status line shows the dialect's name; if the dialect file cannot be read, the problem is reported like any other error. To build a dialect, use the [[Dialector]]; to move a template to another dialect, [[Translating Templates]].

## Find and replace

| Key | |
|---|---|
| **Ctrl+F** | Find |
| **Ctrl+R** | Replace |
| **Ctrl+L** | Search again (repeats the last find or replace) |
| **Ctrl+G** | Go to line number |

The dialogs are the classic ones: case sensitive, whole words only, regular expressions (with `\1` groups in the replacement), forward or backward, from the cursor or the entire file, and *prompt on replace* to confirm each change. The selected text, or the word under the cursor, is proposed as what to find.

![the Replace dialog](images/replace.png)

## Editing keys

The usual ones work: arrows, Home/End, PgUp/PgDn, Shift to select, **Ctrl+Z** / **Ctrl+Y** undo and redo, **Ctrl+X/C/V** cut, copy and paste, **F7** select all, **Tab** indents. **Ctrl+Space** opens [[Completion]], **Ctrl+Enter** goes to the template an include points to (see [[Checking Templates]]).

## Other files

Data files (`.json`, `.dialect`) are Div JSON: see [[Data Files]]. Any other file opens as plain text.
