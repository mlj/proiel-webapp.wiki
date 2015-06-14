**These instructions refer to version 1.5.0 or above of the application**

# Importing text

To import a text the text must be available as PROIEL XML.

Converting an electronic text to PROIEL XML is usually the most time-consuming aspect of importing a new text. If the original text is pure text, the `proiel tokenize` command can produce a PROIEL XML file that can be imported directly. 

```
proiel tokenize raw_text.txt > new_text.xml
```

Before importing a text using `rake proiel:text:import` it is sensible to verify that the PROIEL XML is valid. The command `proiel validate` will validate the XML file using the relevant schema and perform additional integrity checks that cannot be expressed in the schema:

```
proiel validate new_text.xml
```

A text on PROIEL XML format can be imported by using the following rake task:

```
bundle exec rake proiel:text:import FILE=new_text.xml
```

If the XML file already contains ID attributes for sentences, tokens and other objects, these will be ignored when the file is imported. It is possible to record the old and new IDs by specifying a value for `ID_MAP_FILE` upon import:

```
bundle exec rake proiel:text:import FILE=new_text.xml ID_MAP_FILE=new_text.csv
```