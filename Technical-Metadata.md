This is a baseline application profile for technical metadata properties attached to binary objects in a repository.

For specific formats (image, video, web archive) other properties will be useful. In general, we encourage reusing existing vocabularies, particularly those vocabularies that are both actively maintained and those that are already used by this profile.

## Vocabularies

| Prefix | Namespace |
| ----- | ----- |
| ebucore | http://www.ebu.ch/metadata/ontologies/ebucore/ebucore# |
| rdfs | http://www.w3.org/2000/01/rdf-schema# |
| premis | http://www.loc.gov/premis/rdf/v1# |
| premishash | http://id.loc.gov/vocabulary/preservation/cryptographicHashFunctions/ |
| rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns# |
| pronom | http://reference.data.gov.uk/technical-registry/ |
| sweetjpl | http://sweet.jpl.nasa.gov/2.2/reprDataFormat.owl# |

## Properties

| Property | Definition | Values |
| ----- | ----- | ----- |
| ebucore:filename | File name | Required: Original name of the file, e.g. "yul-269695.OBJ.pdf" |
| ebucore:fileSize | File size in bytes | Required: File size in bytes, e.g. "709162" |
| rdfs:label | Descriptive label | Recommended: User-provided label, e.g. "Unmodified original" |
| ebucore:dateCreated | Date created | Recommended: Date in a standardized format (e.g., W3C DTF profile of ISO 8601) |
| premis:hasMessageDigest | File Hash | Recommended: SHA-1 checksum of the file content |
| premishash:md5, etc. | MD5 checksum of the file content | See the [PREMIS crypographic hash functions](http://id.loc.gov/vocabulary/preservation/cryptographicHashFunctions.html) for recording other types of checksums. |
| rdf:type | File use | Recommended: URI from PCDM [File Use Vocab](https://github.com/duraspace/pcdm/blob/master/pcdm-ext/use.rdf) indicating the relationship of the file to the containing object |
| ebucore:hasMimeType | MIME type | Recommended: e.g., "application/pdf" |
| ebucore:dateModified | Date modified | Date in a standardized format (e.g., W3C DTF profile of ISO 8601) |
| dc:format | File format | Pronom ID (e.g., "fmt/20") or URI from PCDM [File Format Types Vocab](https://github.com/duraspace/pcdm/blob/master/pcdm-ext/file-format-types.rdf) |
| sweetjpl:hasByteOrder | Byte order | sweetjpl:ByteOrder instance indicating the file's byte ordering, e.g., sweetjpl:LittleEndian |

## Detailed Technical Metadata Captured as XML
If you are using a detailed technical metadata, such as FITS output, and you have a NonRdfSource repository Object, the following recommendation conforms to PCDM structure:

The PCDM documentation suggests using a hasRelatedFile property for these types of files
Use the iana:describes / iana:describedBy properties to link such "related" files to their source files. E.g.: 

```
<> a pcdm:Object ;
     pcdm:hasFile </some/source/file> ;
     pcdm:hasRelatedFile </some/fits/xml/output> .

</some/source/file> a pcdm:File .

</some/fits/xml/output> a pcdm:File ;
     iana:describes </some/source/file> .
```