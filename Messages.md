Messages file: /plugins/PLUGINNAME/Language

### Display a Message as a Title or Actionbar
Example:

      pvp-warning: '&cYou entered a pvp zone.'

Insert `#t#` (Title) or `#c#` (Actionbar) in front of the message:

      pvp-warning: '#t#&cYou entered a pvp zone.'

Titles also accept {newline} to go into a new line.


### Disabling messages
Example: Disabling land enter messages in Lands:

    enter:
      land: '#t#&2&l{land}{newline}&3{title}'
      safezone: '#t#&2&l{land}{newline}{title}'

Set them to a empty string:

    enter:
      land: ''
      safezone: ''

The welcome messages won't display anymore.

### Clickable Chat Messages
You can make every chat message clickable. Means you can set a hover, command or suggested command (copy to cmd input).
Please note that this is not applicable to general strings like prefix etc.

How to configure custom text:

1. Syntax for custom text:\
`[T]Custom text[/T]`

2. Hover:\
`[T]Custom text[H]This is a hover[/H][/T]`

3. Command: 
* Execute command:\
`[T]Custom text[H]This is a hover[/H][C]Lands help[/C][/T]`

* Suggest command:\
`[T]Custom text[H]This is a hover[/H][SC]Lands help[/SC][/T]`


