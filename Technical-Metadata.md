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