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


