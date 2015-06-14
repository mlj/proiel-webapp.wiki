**These instructions refer to version 1.6.0 or above of the application**

# Importing text

To import a text the text must be available as PROIEL XML.

Converting an electronic text to PROIEL XML is usually the most time-consuming aspect of importing a new text. If the original text is pure text, the `proiel tokenize` command can produce a PROIEL XML file that can be imported directly. 

```
proiel tokenize raw_text.txt > new_text.xml
```

Before importing a text using `rake proiel:text:import`, the PROIEL XML file should be validated:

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

The ID mapping file is a CSV file with the object type in the first column, the ID in the XML file in the second column and the new, generated ID in the database in the third column:

    token,268872,2582728
    token,268873,2582729
    token,268874,2582730
    token,268875,2582731
    token,862448,2582732
    sentence,14783,218784

# Exporting text

The task `proiel:text:export` exports texts and their annotation. The text to export is identified using the variable `ID`, which should correspond to the numeric ID of the corresponding `Source` object in the database. If no `ID` is given, all sources will be exported:

```
bundle exec rake proiel:text:export ID=1
```

The text will be exported as a PROIEL XML file, which by default will be placed in `public/exports`.
The variable `DIRECTORY` can be used to override the export directory. It can also be modified in the application configuration by changing the value of `config.export_file_path`. The filename itself is generated from the `citation_part` attribute of the source or the `id` attribute if no `citation_part` has been set.

The file should be validated after the export has concluded:

```
proiel validate exported_text.xml
```

# Validating PROIEL XML

PROIEL XML can be validated using the command `proiel validate`:

```
proiel validate mytext.xml
```

If you wish to validate the XML yourself, you will find the relevant XML Schmea file `proiel.xsd` in the directory `public/exports` of `proiel-webapp`, which can be used with the tool `xmllint`, for example, like this:

```
xmllint --nonet --noout --path public/exports/ --schema public/exports/proiel.xsd mytext.xml
```

Note, however, that `proiel validate` performs additional integrity checks that cannot be expressed in the schema.



