# Agenda

Date: [Monday, December 7, h 15:00 (CET)](https://everytimezone.com/s/bdfa1ab4)

- Invited Speaker: Ilaria Tiddi (Vrije Universiteit Amsterdam)
- SPARQL access
  - Naming the `SERVICE` IRI scheme: `facade-x:` and alternatives ([#52](https://github.com/w3c-facade-x/facade-x-specs/issues/52), see the email to the list)
  - "Options as triples" ([#57](https://github.com/w3c-facade-x/facade-x-specs/issues/57)) and the move of `fx:properties` to `fxe:` ([#55](https://github.com/w3c-facade-x/facade-x-specs/issues/55))
- Discuss timeline and plans towards v0.5 -> v1.0 ([#51](https://github.com/w3c-facade-x/facade-x-specs/issues/51))
- A logo for the Community Group
- AOB

[Link to join the meeting](https://teams.microsoft.com/meet/326570009614327?p=749l5ZirHN37RslI5p)
[Timezone](https://everytimezone.com/s/bdfa1ab4)


---

# Minutes

**Attendees:** Enrico Daga, Luigi Asprino, Ilaria Tiddi, Mathias Vanden Auweele, Michele Geremia Ceriani

**Video recording**: https://youtu.be/7NeaaSmatDw

Enrico Daga chaired the meeting. Most of it was devoted to the invited talk by Ilaria Tiddi on using Facade-X and SPARQL Anything in teaching and research, and to the discussion that followed. The remaining minutes were used for a quick pass over the specification work, the timeline and the CG logo.

---

## Invited Speaker: Ilaria Tiddi (Vrije Universiteit Amsterdam)

Ilaria is an assistant professor at the Vrije Universiteit Amsterdam (VU). She works on knowledge graphs for explainable AI, hybrid human-AI collaboration, robotics and AI-assisted scientific discovery. She presented how she uses SPARQL Anything in her course, in master's theses, and where she sees room for it in further research.

### Teaching

- **Context.** The VU teaches semantic technologies in both its AI bachelor (Knowledge and Data, second year) and its AI master (knowledge graphs and semantic technologies, first year). The two-month master's course covers the full stack: RDF/RDFS modelling, ontology engineering, SPARQL, (semi-)automated knowledge graph construction, machine learning over knowledge graphs, validation, and more advanced topics such as RDF-star. Students watch videos at home and work on notebooks in class.
- **SPARQL Anything in the course.** It was introduced last year, with content adapted together with Enrico, for the class on automated knowledge graph construction; Ilaria was not fully satisfied with the tools used before (e.g. OpenRefine). The class had a recap of SPARQL, the basics of SPARQL Anything, and a hands-on notebook on converting structured data (CSV or JSON).
- **Exercise.** Students converted JSON files describing workflows, produced by a tool for boxology, into PROV using `CONSTRUCT` queries. It showed that a relatively easy exercise can be built on data not seen before, and that the approach is flexible with respect to the source. The time available was short for the students.
- **Next edition.** Ilaria plans to use SPARQL Anything again, this time with robotics data.

### Master's theses

- **Robotics** (thesis idea): converting the structured output of robot sensors (perception, depth, motion) and aligning it with DBpedia schemas or common-sense ontologies.
- **Compliance with the EU AI Act** (thesis idea, with Enrico): describing a company's steps, records and verifications with a process ontology, to help check that its risk management process complies with Article 9, with possible validation through SHACL shapes.
- **Infrastructure data** (completed thesis, with TNO): a client had data on the condition of bridges and other infrastructure, spread over separate systems with different terminologies. An existing Apache Jena pipeline converted CSV files to RDF, but the concepts were not aligned with formal vocabularies, the semantics was implicit in the Java code, and there was no way of validating the result. The student mapped the CSV files to the internal data model and used SPARQL Anything for the conversion in place of the Jena pipeline. The declarative approach was more flexible and its results could be inspected directly by the users. With the amount of data involved, the work eventually reached the limits of the tool; this was considered acceptable for prototyping and research purposes.

### Research directions

- **Robotic perception.** Ilaria's PhD student Mark developed an ontology for robotic knowledge acquisition, linked to SSN and OBOE, describing sensors, observations, measurements and procedures. SPARQL Anything could offer a more flexible way to convert the sensor data, which is pushed continuously and requires the knowledge graph to be built dynamically.
- **Natural language input.** A PhD student supervised with Paul Groth (University of Amsterdam) has built a library that runs language models locally to construct RDF knowledge graphs from text, compliant with a chosen ontology, with entity linking (e.g. to Wikidata) and provenance in PROV. Since SPARQL Anything does not cover text yet, Ilaria suggested exploring a connection between the two.

### Lessons learned

- SPARQL Anything works well for teaching automated knowledge graph construction, but it needs more time than a two-hour class (probably three or four hours).
- It helps reduce the cost of data integration, in the experience of the research projects where it was used.
- Data integration is a common problem, also in areas where it is not recognised as such, e.g. robotics.
- It is worth investigating how LLMs, which are good at extracting structured knowledge from text, can be connected to it.

### Discussion

**Community-specific dialects.** Enrico observed that many communities use dialects built on top of common formats such as JSON and XML (e.g. in NLP, image annotation, or IIIF in cultural heritage), whose semantics might be mapped to the facade in a more intuitive way. It could be worth studying mappings for such dialects, driven by specific downstream applications.

**Educational material and an open book.** Ilaria would find a community-level set of clear, step-by-step exercises very useful, also as a way to convince people of the value of the approach. Enrico proposed that the CG curate an **open online book** with incremental tutorials on Facade-X, since the existing material is scattered.

- The starting point would be the material on the [ISWC 2026 tutorial website](https://w3c-facade-x.github.io/iswc2026-tutorial/), which Enrico showed, together with the slides from Ilaria's course.
- Ilaria pointed out that students, unlike practitioners, do not start from a need, so they must see a clear value and the language must be simpler. She suggested splitting the notebooks into small steps over about four sessions: the basics first (including a SPARQL crash course and `CONSTRUCT`), and the success stories at the end.
- Enrico added that an introduction to the Facade-X concepts (e.g. containers) and to how they look in a graph is needed.
- The book, or open course, could accompany v1.0 of the specification. It would teach **Facade-X for data integration**, with SPARQL Anything used as the open-source reference implementation.
- Ilaria offered to help with the educational material, and Enrico suggested she could validate that concepts are introduced incrementally. She will teach knowledge graphs for robotics from 2028, so having material ready by spring 2028 would be useful.

**Robotics as a stress test.** Robot data are structured but arrive as a continuous stream. Enrico noted that data integration pipelines usually run at discrete points in time, chosen by whoever manages them, whereas a robot needs its current state reflected as soon as possible: a stress test for Facade-X engines, especially when a reasoner needs an ontological view of the data. In Ilaria's experiments so far, mostly single snapshots of the graph have been tested. She can share a demo video and knowledge graphs recorded at different points in time. Enrico suggested that this scenario could also become a challenge.

**Healthcare as a use case.** Ilaria mentioned a colleague working on a European project on AI and health, in which hospital-related entities face data integration problems. While robotics stresses **velocity**, this scenario stresses **heterogeneity**: many sources with no shared vocabularies or standards.

**What students find difficult.** Luigi asked which part of the approach is hardest to learn. Ilaria answered that it is mainly the SPARQL experience required: her students have only seen basic triple patterns and some `OPTIONAL`, and `SERVICE` is explained but hardly practised. The idea of mapping data is also not clear to them, while the syntax itself is learned relatively quickly. More generally, the semantic technology stack can look to students like a stream of tools, which is why she now teaches with Python notebooks only. Exercises that integrate easily with other tools would help.

---

## SPARQL access

There was little time left for this item, which Enrico touched on briefly; most of the work takes place on GitHub.

### Naming the `SERVICE` IRI scheme

Enrico recalled the recent discussion on changing the IRI scheme of the `SERVICE` clause to Facade-X, which he finds a good solution ([#52](https://github.com/w3c-facade-x/facade-x-specs/issues/52)). SPARQL Anything would then be just a reference implementation of the specification.

### "Options as triples" and the move of `fx:properties` to `fxe:`

Not discussed ([#57](https://github.com/w3c-facade-x/facade-x-specs/issues/57), [#55](https://github.com/w3c-facade-x/facade-x-specs/issues/55)).

### Other specification topics

Enrico mentioned other points under discussion on GitHub:

- **Metamodel**: it will probably be renamed to **model**, for simplicity. It is currently expressed in predicate logic; an open question is to what extent it can be expressed in OWL. Alternative formalisations are also being discussed.
- **What is gained and lost in the transformation**: an example is the ordering of keys, which is quite challenging. The discussion helps to understand the limits of the facade, and what the group is happy to lose in exchange for simplicity of access and use.

---

## Discuss timeline and plans towards v0.5 -> v1.0

Enrico summarised the timeline while discussing the educational material ([#51](https://github.com/w3c-facade-x/facade-x-specs/issues/51)):

- **v0.1**: already drafted.
- **v0.5**: the next major release, planned for **March 2027**.
- **v1.0**: the first validated set of specifications, planned for **September 2027**, possibly accompanied by the open book/course.

---

## A logo for the Community Group

The CG still needs a good logo: the one currently used on the YouTube channel is not satisfactory. Enrico proposed to generate some candidates (e.g. with image generation tools), prepare a shortlist of sufficiently different proposals, and share it on the mailing list to collect votes and opinions, so that the preferred elements can be consolidated. Ilaria mentioned the European Union's use of a survey for a design choice as a possible model. Enrico or Luigi will start a thread on the mailing list.

---

## AOB

No other business was raised.

---

## Actions

| Who | Action |
|-----|--------|
| Ilaria | Share the slides of the talk with Enrico |
| Ilaria | Join the Community Group on the W3C website |
| Ilaria | Share the robotics demo video and sample knowledge graphs recorded at different points in time |
| Ilaria | Tell her colleague working on AI and health about the approach |
| Enrico, Ilaria | Continue the conversation on the open book/course, starting from the ISWC tutorial material |
| Enrico, Ilaria | Discuss offline the robotics scenario as a stress test, and possibly a challenge, for Facade-X engines |
| Enrico, Luigi | Prepare logo proposals and start a thread on the mailing list |
| Enrico, Luigi | Look for a presenter for the January meeting |

---

## Next meeting

The next meeting will be on **Monday, 11 January 2027**. There is no invited presenter yet.
