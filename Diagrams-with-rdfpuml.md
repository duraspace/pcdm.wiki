Tracking: https://github.com/duraspace/pcdm/issues/46

I got a tool **rdfpuml** that makes diagrams from **actual turtle** using [PlantUML](http://plantuml.com). Eg I took the [Multi_Page_TextWork](https://wiki.duraspace.org/display/FF/PCDM+Examples#PCDMExamples-Multi-PageText(Multi_Page_TextWork)) example.
- Fixed it up (rationalized URLs, added prefixes), saved as gist [PCDM_Multi_Page_Text.ttl](https://gist.github.com/VladimirAlexiev/a38bfe124351d1354895#file-pcdm_multi_page_text-ttl).
- Processed with my tool to make PCDM_Multi_Page_Text.puml
- Processed with PlantUML. The result ([click for full size](https://cloud.githubusercontent.com/assets/536250/13745307/fdccc300-e9f5-11e5-8a94-5c79acbf60bb.png)):

![PCDM_Multi_Page_Text.png](https://cloud.githubusercontent.com/assets/536250/13745307/fdccc300-e9f5-11e5-8a94-5c79acbf60bb.png)

I can also add a colored circle. Currently puml supports only one per node, but the dev is very responsive so he could add more ([click for full size](https://cloud.githubusercontent.com/assets/536250/13745833/dc3b4650-e9f8-11e5-8ca4-0fa9e3a109e4.png)):

![pcdm_multi_page_text-circles](https://cloud.githubusercontent.com/assets/536250/13745833/dc3b4650-e9f8-11e5-8ca4-0fa9e3a109e4.png)

The benefits of generating from actual Turtle is that you ensure consistency between what you state and what you show. I'm using this to make:
- Mappings of museum data (Getty CONA) to CIDOC CRM: https://twitter.com/valexiev1/status/703130090201153536 and https://twitter.com/valexiev1/status/641251950605041664
- Holocaust Research into Jewish social networks for EHRI: https://twitter.com/valexiev1/status/676861087409643520
- NLP2RDF (NIF) representations for FP7 Multisensor: http://vladimiralexiev.github.io/Multisensor
- FrameNet to NIF: http://vladimiralexiev.github.io/Multisensor/FrameNet ([paper](http://vladimiralexiev.github.io/Multisensor/FrameNet/paper.pdf) accepted to LDL 2016)

But what I'd really love is for someone to hack this to visualise RDF Shapes. Perl monks wanted!

If you're interested, drop me a note on github/gist (VladimirAlexiev) or skype:valexiev1.