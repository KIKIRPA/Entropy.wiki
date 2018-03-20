Specification pre-1.0 (20180320) UNFINISHED DRAFT

_Note: currently Entropy does not yet fully comply with these specifications. The actual purpose of this document is to create unambiguous guidelines for future development._

# Introduction

The main two goals of an Entropy server deployment are long-term storage of laboratory-created data and/or dissemination of these data and related metadata inherently bound to the experimental data. Both goals come with specific storage requirements for data and metadata. A long-term storage strategy requires storing (meta)data in a archival-ready format that guaranties its usability in the long term. This requires open, self-explaining and well-specified data formats, preferably human-readable. This permits the future users to open, rework and reinterpret the data at any time. If all compatible software is lost or unfunctional on future hardware, one should be able to develop a new, simple conversion tool. For the dissemination of data, immediate, efficient and complete access to the data and metadata is crucial. If users with different equipment and software set-ups need to access the same data, file formats are an issue. Open formats designed for long-term archival often can't be used in proprietary software packages. Depending on the analytical technique and the type of data, a number of semi-universal and sometimes closed formats exist that can be read by many packages. Examples of these are the Thermo/Galactic SPC format used in spectroscopic techniques and netCDF for hyphenated chromatograpic techniques. Unfortunately these formats lack a universal way of storing metadata in a well-specified manner. In most cases this means that metadata gets lost of is inaccessible when using other software packages than the one is was created with.

Upon uploading data and metadata to the Entropy server, the data and its metadata will be stored in a single JSON-based file format. This format itself-explaining, open and human-readable. JSON is a web-based communication standard originaly created for JavaScript, but is nowadays well supported in any programming language. This makes a JSON-based file format ideal for both long-term archival purposes and for rendering the data and metadata on a web-based platform such as Entropy. However, the magnitude of analytical techniques, types of data that is created and metadata schemes that are required to describe sample and measurement, demand flexible specification that allow to store very diverging types of (meta)data.

This document will describe the JSON-based file format as used by Entropy. In the future this specification may be further extended in order to support more types of data, although all efforts will be taken to guaranty compatibility with earlier created data files (forward compatibility). 


# Basic structure

The basic structure of an Entropy data file is defined by a limited number of main fields, characterised by a field name. These main field names are:
- `type`        (required; data type mapped in the datatypes configuration)
- `meta`        (strongly advised)
- `license`     (optional)
- `data`        (strongly advised, cannot be combined with dataset)
- `datalink`    (optional)
- `dataset`     (optional, cannot be combined with data and/or datalink)
- `units`       (optional)
- `annotations` (optional)
- `attachments` (optional)
- `options`     (optional)

Main fields can either have a discrete field value attributed to them, or contain one or more subfields, which in turn can contain values or subfields, etc. In most cases subfield will have subfield names, but this is not required, in which case Entropy will number them with integer values in the order in which they are mentioned in the data file.

Field names are strings that can contain the characters a-z, A-Z, 0-9, spaces, underscores and minus signs. The `:+^` characters are not allowed. Most other characters will be accepted, but their use is highly depreciated and might break Entropy (now or in a future version). For indexing and searching, Entropy will make an abstraction of the field names to enable loose comparison. Herein the field name is lowercased and all special characters are removed; the resulting search term is only composed of the characters a-z and 0-9. As a consequence, field names `type`, `Type`, `TYPE` and even `t_y_p_e` are considered equal. If two Entropy data files use different variants of field names, Entropy will be able to correlate them. However, it is not allowed to use multiple field names that would translate to the same search term within the same Entropy data file [although Entropy's import module currently doesn't check against this].

Despite the abstaction of field names for loose comparison, using capitals spaces and special characters in field names is nevertheless useful, because it represents the intended syntax. E.g. a field name `C.I. number` is more informative than `cinumber`. Entropy will use the notation supplied in the data file (uppercasing the first character) for displaying the information, but for indexing, grouping and searching it will use the abstracted search term.

**Note:**

The colon, plus and caret signs are reserved characters and cannot be used in field names. Colons are used to describe a field in the hierarchical structure of an Entropy data file. E.g. the search term `meta:sample:name` is used to retrieve the sample `name`, which is a subfield of `sample`, which in turn is a subfield from `meta`. The plus sign is used to retrieve to subfields simultaneously, e.g. `meta:sample source:0:identifier+source`, and the caret sign is used to request a specific part/format of a timestamp.


# Main fields

## TYPE

The `type` field is **required** and its value is a **string** indicating the type of the data. The datatypes configuration file (usually located in %entropy installatin path%}/config/datatypes.json) defines and configures the different datatypes supported by Entropy. The abstracted value of `type` will be compared has to correspond with one of the datatypes (or one of their aliasses). If no `type` field is present, or does not correspond to a preset, the Entropy data file is invalid. The `type` field cannot be subdivided into subfields.

## META

All metadata on the measured sample, the analytical instrument used, the experimental parameters etc can be described in the `meta` field. Within this field almost any metadata scheme can be fitted by using hierarchically structured subfields. Different metadata schemes can be used for different types of data, different sources, or even on an individual base: theoretically each measurement can have its own distinct metadata schema, if that would be desired. It is highly recommended to divide the `meta` into logical subfields, such as `sample` for sample description, `instrument` for the description of the analytical instrument, `parameters` for the description of the experimental parameters, etc. Each of those subfields can be further subdivided as desired. 

The `meta` field is **optional** (but highly recommended), and its value should be **divided into subfields**.

## LICENSE

Entropy is about sharing knowledge and giving peers the possibility to reuse analytical data. With the `license` field the license terms can be supplied on individual measurements. License terms supplied within the Entropy data files overrule those defined in the library/repository settings, and those chosen as default license for the Entropy instance. The `license` field is **optional** and its value is a **string** (and thus cannot be subdivided). Its value, in abstracted form, will be compared to the preset licenses as defined in the configuration file (usually located in %entropy installatin path%}/config/licenses.json). This file contains layouts/formats for a number of Creative Commons licenses that will be used to display the license in a properly formatted way in different situations (html, jcamp-dx,...). Alternatively, in stead of using a preset, it is possible to write custom license terms into this field - no length restrictions, but without the possibility to have adaptive layouts, hyperlinks and images.

## DATA

The `data` field contains the numerical data of the measurement, the raw and unannotated series of numbers. The format in which these are supplied depends on the ´viewer´ property of the datatype, as defined in the datatypes configuration file. At this moment, only two viewers are implemented or planned: two-dimensional `xy` data (e.g. spectra, mass spectra, etc) and `images`. 
- The `xy` viewer expects data represented as a series of couples of x and y values. In practice, the `data` field is subdivided into unnamed subfields, which in turn contain unnamed subfield with the x and y values, as floating-point numbers.
- The `images` viewer expects an list (unnamed subfields) of images, uploaded by/into Entropy.

The `data` field is **optional** (but highly recommended), but **cannot be used as a main field in conjuction with a `dataset` field**.

## DATALINK

Entropy and most likely the server hardware are not equiped for converting and consulting enormeous datasets. The `datalink` field is used to link to very large data cubes, instead of including the data in the Entropy data file. This **optional** field must contain a (stable) **URL to the data file** located on the same webserver or on an accessible external server. Entropy will not upload, open or convert this data, and will not check for the availability of the data file.

Using `datalink` devaluates Entropy to a metadata database, merely linking to the actual datasets. Since Entropy will not open the linked data files, there is no viewer for previewing the complete data on the web interface. This can be compensated by adding partial data into `data`, such as an extracted twodimensional graphic or one or more images. Entropy's data view page will display the images, the metadata and the link to the complete data file.

## UNITS

The `units` field allows to define the units of the data. The format in which these are supplied depends on the ´viewer´ property of the datatype, as defined in the datatypes configuration file. For `xy` data, the units should be supplied as subfields for the x and y axis containing the names for those axes. Ideally the axis names correspond to the json axis names in the datatypes configuration file, but will search in the other synonyms too. If not found, or if no `units` field is present, Entropy will display the default axis names defined in the datatypes configuration file.

While uploading data in the import module, Entropy will try to correlate eventually supplied names to those in the datatypes configuration file, if not found, or not set, Entropy will add the default axis names to the data file.

The `data` field is **optional**. It is highly recommended in case a `data` main field with numerical information is set. It is however depreciated in case a `dataset` field is present; in this case, it is highly recommended to store the `units` as a subfield in each of the datasets separately.

## ANNOTATIONS

Future versions of Entropy will have to possibility to store and display annotations of the data, e.g. peak attributions in spectra. These can be stored in the `annotations` field; the format depends on the ´viewer´ property of the datatype, as defined in the datatypes configuration file.

An untested implementation is available for the `xy` viewer. Annotations are stored as a list of unnamed fields, subdivided in `x`, `shortText` and optionally `text` fields. These subfield contain respectively a floating point numerical value where the annotation label should be displayed on the graph, short text that will be displayed on the label, and a longer text that will be displayed when hoovering over the label.

The `annotations` field is **optional**, and will be overruled by eventual `annotations` subfields present in datasets.  

## ATTACHEMENTS



## DATASET



## OPTIONS



# Schema for single datasets

## Unique identification "id"

The id is a unique string that unambiguously identifies a measurement in the Entropy repository. Allowed characters are (lowercase [CHECK]) letters (a-z), digits and underscores. Uppercase letters will be lowercased and all other unsupported characters will be automatically replaced by underscores when importing data.

While having a "id" field is not required and is depreciated in an Entropy data file containing a single measurement, an "id" field will be required while importing data. In single measurement files, the id will be used as the file name (supplemented with the .json extension). 




# Schema for multiple datasets

## full measurement structure:
- id    (required)
- type  (required, mapped in DATATYPES)
- units (optional, preferably set separately for each dataset)
    - x
    ...
- annotations (optional, preferably set separately for each dataset)
- attachments
- options (optional, entropy system parameters for import/export filters)
    - import
        - ascii
    ...
- meta  (not required, flexible structure, but advised to contain the following subsections)
    NOTE: metadata stored on root level should not be supported any longer!
    - sample
    - instrument
    - contributor
    - ...
- dataset   (required, subdivided in different datasets)
    - default
        (! should not contain an id!)
        - type  (optional, overriding global value)
        - meta  (optional, is merged with global meta, overriding existing values)
        - units (optional, overriding existing values)
        - annotations
        - attachments
        - data          (data xor datalink is required)
        - datalink
        - options   (optional, is merged with global options, overriding existing values)


### measurement structure for a single dataset
- id            (string: global only)
- type          (string: override)
- units         (array:  merge)
- annotations   (array:  override)
- attachments   (array:  merge)
- options       (array:  merge)
- meta          (array:  merge)
- data          (array:  override)
    OR
- linkeddata    (string: override)

# Examples

Raman spectrum with a simple metadata scheme and a single dataset (shortened)
```
{
    "type": "Raman 785nm",
    "meta": {
        "sample": "Pigment Red 1",
        "instrument": "Renishaw inVia Raman microscope",
        "parameters": "785 nm, 1mW, 1x20s",
        "contributor": "Wim Fremout (KIK-IRPA)",
        "samplesource": "Para red, Sigma-Aldrich"
    },
    "dataset": {
        "default": {
            "data": [
                [
                    113.2559,
                    0
                ],
                [
                    113.738,
                    2.377197
                ],
                [
                    114.2202,
                    0.498962
                ]
            ]
        }
    }
}
```

Raman spectrum with a (simplified) IRUG metadata scheme and a single dataset (shortened)
```
{
    "type": "Raman 785nm",
    "meta": {
        "sample": {
            "name": "Pigment Red 1",
            "class": "Beta-naphthol",
            "colour": "Red",
            "CI number": "C.I. 12070"
        },
        "instrument": {
            "spectrometer": "Renishaw inVia Raman microscope",
            "software": "WiRE 2.0",
            "detector": "CCD",
            "class": "dispersive"
        },
        "parameters": {
            "source": "785 nm",
            "power": "0.24 mW",
            "range": "100-1800 1\/cm",
            "data collection": "scanned",
            "integration time": "15 sec",
            "accumulations": "30"
        },
        "contributor": {
            "analyst(s)": "Wim Fremout",
            "institution": "Royal Institute for Cultural Heritage (KIK\/IRPA)",
            "address": "Jubelpark 1, 1000 Brussels, Belgium",
            "tel": "+32 2 739 68 46",
            "fax": "+32 2 732 01 05",
            "email": "wim.fremout@kikirpa.be"
        },
        "samplesource": [
            {
                "sample source": "Sigma-Aldrich",
                "sample identifier": "Para red (SIAL 100994)"
            },
            {
                "sample source": "Royal Institute for Cultural Heritage (KIK\/IRPA)",
                "sample identifier": "CP#3255 (PR1 E)"
            }
        ],
        "measurement": {
            "analysisid": "22\/100907\/04",
            "timestamp": "07\/09\/2010"
        }
    },
    "jcamptemplate": "SOP_KIK_R785.dxt",
    "dataset": {
        "default": {
            "data": [
                [
                    1800.949,
                    312.343
                ],
                [
                    1799.985,
                    2148.543
                ],
                [
                    1799.021,
                    4328.637
                ]
            ]
        }
    }
}
```
