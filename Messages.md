Messages file: /plugins/PLUGINNAME/Language

### Display a Message as a Title
Example:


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


