I got a tool **rdfpuml** that makes diagrams from **actual turtle** using [PlantUML](http://plantuml.com). Eg I took the [Multi_Page_TextWork](https://wiki.duraspace.org/display/FF/PCDM+Examples#PCDMExamples-Multi-PageText(Multi_Page_TextWork)) example.
- Fixed it up (rationalized URLs, added prefixes), saved as gist [PCDM_Multi_Page_Text.ttl](https://gist.github.com/VladimirAlexiev/a38bfe124351d1354895#file-pcdm_multi_page_text-ttl).
- Processed with my tool to make PCDM_Multi_Page_Text.puml
- Processed with PlantUML. The result ([click for full size](https://cloud.githubusercontent.com/assets/536250/13745307/fdccc300-e9f5-11e5-8a94-5c79acbf60bb.png)):

![PCDM_Multi_Page_Text.png](https://cloud.githubusercontent.com/assets/536250/13745307/fdccc300-e9f5-11e5-8a94-5c79acbf60bb.png)

I can also add a colored circle. Currently puml supports only one per node, but the dev is very responsive so he could add more ([click for full size](https://cloud.githubusercontent.com/assets/536250/13745833/dc3b4650-e9f8-11e5-8ca4-0fa9e3a109e4.png)):

![pcdm_multi_page_text-circles](https://cloud.githubusercontent.com/assets/536250/13745833/dc3b4650-e9f8-11e5-8ca4-0fa9e3a109e4.png)

The benefits of generating from actual Turtle is that you ensure consistency between what you state and what you show. I'm using this to make mappings of museum data to CIDOC CRM. If you're interested, drop me a note on github/gist (VladimirAlexiev) or skype:valexiev1.