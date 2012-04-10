# Juxta Web Service API

## Sources

* content types: application/json, multipart/form
* /source POST  - returns a json array of source IDs created

If json is posted to this URL, the expected format is:
    
    [ 
       {name: 'name', type: 'xml|txt|url', data: 'data'}
    ]
    For type: txt, data contains the raw text data for the source.
    For type: xml, data contains the raw xml data for the source.
    for type: url, data contains a url that will be spidered for content to make a source.

If the post is a muitipart/form, it is required to have at least two parts. They are either:

    jsonHeader = 
    { 
      sourceName: 'sample.xml',
      contentType = 'text/xml'
    }
    
    sourceFile = a file to be uploaded as a source.

or

    sourceName: 'name.xml',
    contentType: 'text/xml'.
    sourceFile: a file to uploaded as source


NOTE: The multipart form may contain 3 parts. If so, the third will be jsonData.
It must contain data as detailed in the json post example above.

* /source/{id}?range=0,100 (GET) - range is optional
* /source/{id} (DELETE)

## Source Revision Sets

* content types: application/json, text/html
* /source/{id}/revision (GET/POST)

Code:

    GET
    [ 
       {"name": "rev1", "sourceId": 1, "revisionIndexes": [10,34] } ,
       {"name": "rev2", "sourceId": 1, "revisionIndexes": [0,1,2,3,4,5] } 
    ]
    
    POST
    {
        "name": "some",
        "sourceId": "88",
        "revisionIndexes": [0,1]
    }

* /source/{id}/revision/{id} (DELETE/PUT)

Put accepts the same format json as POST, and will update the revision set matching the id with
the information contained in the json data.

## Parsing Templates
 
* content types: application/json text/xml
* /template (POST) - returns list of template ids

Code:

    { 
      name: "tei", 
      root: { uri: "*", prefix: "*", localName: "TEI" }, 
      tagAction: 
        [ 
          { tag: {namespaceUri: "*", namespacePrefix: "*", localName: "div"}, action: "INCLUDE"}, 
          { tag: {namespaceUri: "*", namespacePrefix: "tei", localName: "header"}, action: "EXCLUDE"}, 
        ] 
    }
    
    - OR -
    
    An xml document matching the format of juxta desktop parse template

 * /template/{id} (GET, PUT, DELETE)

## Transform sources into Witnesses

* content type: application/json
* /transform (POST) - returns id of new witness

Code:

    { source: 101, template: 221, revision: 1, finalName: 'foo' }
    NOTES: 
    finalName is optional; if omitted, the name will default to the name of the source
    document minus the extension
    
    revision is optional. If omitted and revisions are present in the source, 
    the witness will contain no revisions.
    
    template is optional. It is not used for text sources. If omitted and source is xml, an 
    existing default profile will be used. If none can be found, all tags will be accepted
    and no newlines will be added.

## Witness


* content types: text/plain, application/xml
* /witness/{id}?range=100,200 (GET, DELETE)

## Comparison Sets 


* content type: application/json
* /set (POST) - returns id of new set

Code:

    Creates the initial comparison set with the specified base text
    This also creates a default tokenizer configuration
    {
      name: 'damozel',
      witnesses: [ 120, 125, 342 ],
      baseWitnessId: 120
    }

* /set (GET) 

Code:

    [
       {id: 1, name: "damozel"}, {id: 2, name: "welcome"}
    ]

* /set/{id} (GET, PUT, DELETE) 

## JXT Import

Note that these calls first require an empty comparison set to be created with the above API.

* /import (POST) 

Code:

    This post must be a multipart/mixed body. 
    One part is named jxtFile and contains the file to be uploaded.
    The other part is a text field named 'setName' which contains the name for the new set.
    The response will be the ID of the set that will contain the imported data.

* /import/{id}/status (GET) - Get status of import process
* /import/{id}/cancel (POST) - Cancel import in progress

## Tokenizer
* content-type: application/json
* /set/{setId}/tokenize (POST)
* /set/{setId}/tokenizer/status (GET)

Code:

     { started: "07/04/2011 10:00:23",
       finished: "Date stamp |  NULL",
       note: "some sort of status message",
       status: "PENDING | PROCESSING | COMPLETE | CANCEL_REQUESTED | CANCELED | FAILED"
    }


* /set/{setId}/tokenizer/cancel (POST)

## Collator

* content type: application/json
* /set/{setId}/collator  (POST/GET)

Code:

    NOTE: all are optional
      {
         filterWhitespace: 'yes',
         filterPunctuation: 'yes',
         filterCase: 'no',
         maxRefinements: 2,
         refinementThreshold: 5
      }

* /set/{setId}/collate (POST)  
* /set/{setId}/collator/status (GET)

Code:

     { started: "07/04/2011 10:00:23",
       finished: "Date stamp |  NULL",
       note: "some sort of status message",
       status: "IDLE | PENDING | PROCESSING | FAILED | CANCELED | COMPLETE"
    }


* /set/{setId}/collate/cancel (POST)

## Comparison Set Visualizations
* content types: text/html
* /set/{setId}/view?mode=heatmap&base=3 (GET)
*  /set/{setId}/view?mode=sidebyside&witnesses=1,3 (GET)

Only available after the set has been tokenized and collated.

## QName Filter

* content types: application/json
* /filter (POST)

Code: 

    { 
      name: "tokens", 
      qnames: 
      [ 
        {namespace: "http://juxtasoftware.org/ns", localName: "token"}  
      ] 
    }

* /filter/{id} (GET, PUT, DELETE)

## Annotations

* content types: application/json (just the ranges), text/html (ranges + text), application/xml (TEI P5)

* /set/{id}/witness/{id}/annotation?filter=juxta&range=100,200&content=yes (GET)

Code:

    filter is optional. If issues, only annotations in the qname filter will be returned
    content=yes is optional. If issued, the text of the annotation will be returned.
    range=100,200 is optional. If omitted the annotations over the entire witness will be returned.
    [
      {"id":1, "name": {"namespace": "http://juxtasoftware.org/ns", "localName": "token"}, "range": {"start": 4,"end": 10}},
      {"id":2, "name": {"namespace": "http://juxtasoftware.org/ns", "localName": "token"}, "range": {"start": 10,"end": 15}}
    ]


* /set/{id}/witness/{id}/annotation (POST)

Code:

    [
      {"name":{"namespace":"http://juxtasoftware.org/ns","localName":"del"},"range":{"start":4,"end":10}}
    ]

* /set{id}/witness/{id}/annotation/{id}&content=yes (GET)

Code:

    param content is optional. If issued, the text of the annotation will be returned

* /set/{id}/witness/{id}/annotation/{id} (DELETE)

## Alignments

* content type: application/json
* /set/{id}/alignment (POST)

Code:

     [
        {
            "name": {
                "namespace": "http://juxtasoftware.org/ns",
                "localName": "change"
            },
            "editDistance": "5",
            "annotations": [
                100,
                102
            ]
        },
        {
            "name": {
                "namespace": "http://juxtasoftware.org/ns",
                "localName": "change"
            },
            "editDistance": "1",
            "annotations": [
                110,
                112
            ]
        }
    ]
    
     Where annotations is a list of exactly 2 existing annotation IDs
     NOTE: editDistance is optional. In cases like a transposition / add / del, there is
               no edit distance and it can be left out


* /set/{id}/alignment/{id} (GET)
* /set/{id}/alignment?range=0,500 (GET)

Code:

    [
        {
            "id": 7,
            "name": {
                "id": 5,
                "namespace": "http://juxtasoftware.org/ns",
                "localName": "alignment"
            },
            "editDistance": 6,
            "annotations": [
                {
                    "annotationId": 11895,
                    "witnessId": 121,
                    "range": {
                        "start": 0,
                        "end": 4
                    }
                },
                {
                    "annotationId": 11898,
                    "witnessId": 120,
                    "range": {
                        "start": 0,
                        "end": 5
                    }
                }
            ]
        },
        ...
    ]