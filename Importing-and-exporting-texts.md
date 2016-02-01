**These instructions refer to version 1.6.0 or above of the application**

# Importing a new text

To import a text it must be in the PROIEL XML format. If you have the text in a pure-text format with UTF-8 encoding, 
the `proiel tokenize` command can produce a PROIEL XML file that can be imported right away: 

```
proiel tokenize raw_text.txt > new_text.xml
```

The `proiel tokenize` command will accept any pure-text file with UTF-8 encoding but will interpret some symbols as headings and references if present:

* A percentage symbol ('%') at the start of a line is interpreted as metadata variable and value.
* A hash symbol ('#') at the start of a line is interpreted as the start of a new `div`. Any text after the hash symbol is used as the heading of the `div`.
* A blank line represents a paragraph break.
* A section symbol ('§') anywhere in the text indicates a reference. The reference ends when whitespace is encountered (and this whitespace is not part of the reference).
* An at symbol ('@') anywhere in the text indicates text that cannot be annotated. The text ends when whitespace is encountered (and this whitespace is not part of the text that cannot be annotated).

`proiel tokenize` tokenizes the text by assuming that any whitespace or punctuation is a token divider, and that periods, colons, semicolons, exclamation marks and question marks (but not commas) are sentence dividers.

All whitespace is replaced by a single space except for line breaks (carriage return, line feed or both), which are preserved (and replaced by U+2028). This is only intended to preserve the formatting of poetry and drama. For prose line breaking within paragraphs should be removed before running `proiel tokenize`.


If the text is more complex, you will have to find another way of converting it to PROIEL XML.

Whichever method you use, it is important that the resulting PROIEL XML file is validated before it is imported:
```
proiel validate new_text.xml
```

Once the PROIEL XML file has been validated, it can be imported:

```
bundle exec rake proiel:text:import FILE=new_text.xml
```

## Importing PROIEL XML with IDs

If the PROIEL XML file already contains ID attributes for sentences, tokens or other objects, these will *not* be preserved as the database engine will generate new IDs for the objects. It is possible to record the old and new IDs by specifying a value for `ID_MAP_FILE` upon import:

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



