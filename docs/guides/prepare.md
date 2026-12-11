---
comments: true
---

# Preparing your data

*This guide is required for anyone creating a Mother Tongues Dictionary, regardless of which path they take ([no code](../nocode/install.md) or [advanced developer](../developer/prerequisites.md)).*

The most time-intensive part of building your dictionary, depending on how you want to publish it, is preparing your data.

## Project folder structure

To generate a sample project that you can edit to suit your needs, use the `mothertongues new-project` command. For example `mothertongues new-project --outdir . --name 'DanishDictionary'` will build a folder called 'DanishDictionary in the current directory'. It will include some sample data ('data.xlsx') and a [MTD configuration file](#mtd-configuration-file) ('config.mtd.json').

```raw
📦DanishDictionary
 ┣ 📜data.xlsx
 ┗ 📜config.mtd.json
```

## MTD Configuration file

!!! tip
    In the [starter](https://github.com/MotherTongues/mtd-starter), the MTD configuration file is found here: `mtd-starter/config.mtd.json`


Every dictionary must have a configuration file, which helps define which data belongs to your dictionary and meta data like your dictionary's [alphabet](#customized-alphabet)


## Sorting your data

Your data will get sorted based on your defined [alphabet](#customized-alphabet). By default, the sorting form is created from the "word" key from each entry and characters that aren't defined in your alphabet will be sorted at the end. If you want ignore certain characters from being sorted, or sort using different data, you can change this in the configuration:

```json hl_lines="7-8"
{
    "config":{
        "L1": "Danish",
        "L2": "English",
        ...
        "alphabet": ["a", "b", "c"],
        "no_sort_characters": [",", "(", ")"],
        "sorting_field": "word",
    },
    ...
}
```

### Customized Alphabet

Adding your custom alphabet allows your entries to be sorted based on that alphabet. If you don't use a custom alphabet, the English alphabet will be used instead.

In your MTD Configuration file, set the `alphabet`
key equal to an array containing the letters in your language's alphabet in alphabetical order:

```json hl_lines="6"
{
    "config":{
        "L1": "Danish",
        "L2": "English",
        ...
        "alphabet": ["a", "b", "c"]
    },
    ...
}
```

You can also set `alphabet` to the path of a `.txt` or `.json` file containing your alphabet. A `.txt` file should list one letter per line, in alphabetical order (blank lines are ignored). A `.json` file should contain an array of letters, like the example above. The path is relative to your MTD Configuration file:

```json hl_lines="6"
{
    "config":{
        "L1": "Danish",
        "L2": "English",
        ...
        "alphabet": "alphabet.txt"
    },
    ...
}
```

### Custom Sort Form (Advanced)

It's possible that you want to sort based on a form other than the `word` or display form by changing the word in some way. To do this, you must adjust the [configuration for your data](#parsing-your-data) to include a transducer. In this example, we are adding a `sort_form` which is just a lowercased version of the `word` and then defining that as the field to sort. You can apply any of the operations from the "RestrictedTransducer" class if you need to do more than just lowercase. See [here](./search.md#index-changing-which-fields-get-searched) for more details.


```json hl_lines="5 13-18"
{
  "config": {
    "L1": "Danish",
    "L2": "English",
    "sorting_field": "sort_form",
    ...
  },
  "data": [
    {
      "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "transducers": [
          {
            "input_field": "word",
            "output_field": "sort_form",
            "lower": true
          }
        ],
        "targets": {
          "word": "A",
          "definition": "B"
        }
      },
      "resource": "data.xlsx"
    }
  ]
}
```

## Building your dictionary entry (by parsing your data)

The configuration file tells MotherTongues where to find your data, as well as how to parse your incoming data into a dictionary entry.

The `resource` element points to your data file. It can be as relative path or an absolute path.

```json h1_lines="10"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "targets": {
            "word": "A",
            "definition": "B",
        }
    },
    "resource": "data.xlsx"
}
```

The `manifest` element of the configuration file describes your data file. 

```json h1_lines="3-4"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "targets": {
            "word": "A",
            "definition": "B",
        }
    },
    "resource": "data.xlsx"
}
```
There are many fields you can include under `manifest`, including:
- `file_type`: the kind of file being imported. Supported types include `xlsx`, `csv`, `tsv`, and `psv`
- `name`: this affects how MTD labels items when they are imported. This is not displayed to dictionary users.
- `skip_header`: Refers to the header in your data file. It can be set to `true` or `false` 
- `use_header`: Refers to the header in your data file. It can be set to `true` or `false`

The `target` element describes how data in your file should be parsed into a dictionary entry. At its most basic level, you need a `word` and `definition`, as seen below. The letters refer the the column in the xlsx file.

```json h1_lines="5-7"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "targets": {
            "word": "A",
            "definition": "B",
        }
    },
    "resource": "data.xlsx"
}
```

You can add much more information to the `targets` node. These fields are optional. If you don't have this information, completely omit them from your config.
- `entryID`: an identifier you use in your data
- `source`: where your dictionary entry came from
- `audio`: audio to be attached to the entry. See [Audio](#audio)
- `example_sentence`: a sentence in L1
- `example_sentence_definition`: a sentence in L2
- `example_sentence_audio`: audio of the L1 sentence. See [Audio](#audio)
- `example_sentence_definition_audio`: audio of the L2 sentence. 
- `img`: see [Images](#images)
- `video`: see [Multimedia](#multimedia)

You can also add custom fields under `target`. While these will not show up on the user interface by default, they can be helpful if you'd like to add something for search, such as root-based searching. For more on indexing, visit [here](./search.md#index-changing-which-fields-get-searched).



### Optional Information

To add information that can be optionally displayed in the UI, you must
point to it in your Data Resource configuration file. For example, if
you wanted to add "Part of Speech" information that could be displayed
optionally and that was present in column "F" of an Excel spreadsheet, you
would add the following to your Data Resource configuration file:


```json hl_lines="7-9"
{
    ...
    "name": "2018 Spreadsheet",
    "targets": {
        "word": "A",
        "definition": "B",
         "optional": {
                "Part of Speech": "F"
            }
    }
}
```

### Multimedia

To add images and audio, you must have the filenames of your files in
your dictionary data resource. Then, change your Data Resource
configuration files to point to the location of the filenames.

#### Images

For images, just add a target for the `img` key. Take the following
example for an Excel spreadsheet with image filenames in column "D":


```json hl_lines="10"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "skip_header": false,
        "transducers": [],
        "targets": {
            "word": "A",
            "definition": "B",
            "img": "D"
        }
    },
    "resource": "data.xlsx"
}
```

#### Audio

For audio, you minimally have to add the filename, but you can also add
a description for the audio (such as a speaker name). You can also choose between `audio` for audio files in
the target language, `definition_audio` for audio files of the
definition, `example_sentence_audio` for audio files corresponding to an
example sentence and `example_sentence_definition_audio` for audio files
corresponding to the definitions of example sentences.

Take the following example for an Excel spreadsheet with audio in
columns "B" & "C" and example sentence audio in column "D". The
descriptions for audio files are in columns "E", "F", and "G"
respectively.

```json hl_lines="10-27"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "skip_header": false,
        "transducers": [],
        "targets": {
            "word": "A",
            "definition": "H",
            "audio": [
                {
                    "filename": "B",
                    "description": "E"
                },
                {
                    "filename": "C",
                    "description": "F"
                }
            ],
            "example_sentence_audio": [
                [
                    {
                        "filename": "D",
                        "description": "G"
                    }
                ]
            ]
        }
    },
    "resource": "data.xlsx"
}
```

#### Mutlimedia path
If your audio, images or video are stored in a different location, you can configure that under `manifest` using the following fields:
- `audio_path`
- `img_path`
- `video_path`

These can be relative paths. Or they can be requested via HTTP/HTTPS, and therefore supports websites that serve your files.

```json hl_lines="6-8"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "skip_header": false,
        "audio_path": "/my/audio/files",
        "video_path": "https://myvideohost.com/myvideos",
        "img_path": "/imgs",
        "targets": {
            "word": "A",
            "definition": "H",
            "audio": [ ...],
            "img": [...],
            "video": [...],
        }
    },
    "resource": "data.xlsx"
}
```

### Semantic Categories

To add semantic categories to your entries, you can make use of both the
`theme` and `secondary_theme` keys in the Data Resource configuration
file. Using these will allow your entries to be sorted based on semantic
categories like "colours", or "animals" etc.

For example, suppose you have an Excel spreadsheet where column "C"
has main categories like "Animals", and column "D" has
sub-categories like "- Fish", and "- Reptiles". Your Data Resource
congfiguration file would have to add the following targets:

```json hl_lines="10-11"
{
    "manifest": {
        "file_type": "xlsx",
        "name": "YourData",
        "skip_header": false,
        "transducers": [],
        "targets": {
            "word": "A",
            "definition": "B",
            "theme": "C",
            "seconday_theme": "D"
        }
    },
    "resource": "data.xlsx"
}
```

## Adding Information to the About Page

To populate the About Page in a Mother Tongues UI, you can add an image by providing a URL to an image in `aboutPageImg`, and you can also provide a description of your dictionary as seen below. The description can be plain text or HTML.

```json hl_lines="7-8"
{
    "config":{
        "L1": "Danish",
        "L2": "English",
        ...
        "alphabet": ["a", "b", "c"],
        "aboutPageImg": "https://placehold.co/600x400",
        "aboutPageDescription": "Here is a description of the dictionary. I can also use <b>HTML</b> here.",
    },
    ...
}
```
