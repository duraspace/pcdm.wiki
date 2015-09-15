| Property | Definition | Values | Equivalent property | Obligation |
| ----- | ----- | ----- | ----- | ----- |
| ebucore:filename | File name | Original name of the file, e.g. "yul-269695.OBJ.pdf" | nfo:fileName, premis:hasOriginalName | Required |
| ebucore:fileSize | File size in bytes | File size in bytes, e.g. "709162" | nfo:fileSize, dct:extent, premis:hasSize | Required |
| rdfs:label | Descriptive label | User-provided label, e.g. "Unmodified original" |  | Recommended |
| ebucore:dateCreated | Date created | Date in a standardized format (e.g., W3C DTF profile of ISO 8601) | nfo:fileCreated, dct:created | Recommended |
| premis:hasMessageDigest | File Hash |  | ebucore:hash, nfo:hasHash | Recommended |
| premishash:md5, etc. | MD5 checksum of the file content | See the PREMIS crypographic hash functions for recording other types of checksums. |  | Optional |
| rdf:type | File Format Type | URI from PCDM File Use Vocab indicating the relationship of the file to the containing object |  | Recommended |
| ebucore:hasMimeType | MIME type | E.g., "application/pdf" | dct:format, pronom:internetMediaType | Recommended |
| ebucore:dateModified | Date modified | Date in a standardized format (e.g., W3C DTF profile of ISO 8601) | nfo:fileLastModified, dct:modified | Optional |
| dc:format | File format | Pronom ID (e.g., "fmt/20") or URI from PCDM File Format Types Vocab | premis:hasFormatName + premis:hasFormatVersion | Optional |
| sweetjpl:hasByteOrder | Byte order | sweetjpl:ByteOrder instance indicating the file's byte ordering, e.g., http://sweet.jpl.nasa.gov/2.2/reprDataFormat.owl#LittleEndian |  | Optional |