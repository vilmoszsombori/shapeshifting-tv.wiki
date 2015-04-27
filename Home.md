# Narrative Structure Language (NSL 2.0)

## Overview

The first version of the narrative structure language – NSL 1.0  – has been developed in the [NM2](http://www.ist-nm2.org) project. It has already been used in the making of two main interactive productions – a soap-like dramatic production entitled Accidental Lovers, broadcast by YLE (Finland), and a documentary entitled A Golden Age – and a number of other experimental productions 2? 3?. NSL 1.0 focused on the representation of non-live interactive TV programmes, across all genres, ranging from dramatic productions, through documentaries, to news, which are authored by professionals.

In [TA2](http://www.ta2-project.eu), NSL is required for the asynchronous video-mediated communication between friends and family that is explored by the MyVideos? demonstrator in the context of a School Concert. More specifically, the following two use-cases rely on narrative spaces described in NSL:
* The Interactive Narrative Exploration use case adds an element of interaction to the presentation of an automatic compilation of the school concert or a particular song. The focus is on viewing automatic compilations, with the option for intuitive interaction to influence the flow of the story, as the story is being compiled/produced. An example of a possible interaction is to change the people on which the story focuses. Based on such interaction, the compilation changes to reflect the viewer’s preferences (e.g. for a particular person). The application can also "learn" users' preferences and automatically adapt the compilations accordingly.
* The Authoring and Editing use case is concerned with the automatic generation of initial playlists from the school concert, based on a set of profile information and explicit configuration choices expressed by the viewer, that encodes several clip configuration options, at various points in the playlist, that the user can tailor at authoring time, with the objective of producing a playlist that can be shared with others.

In this context NSL has been re-specified and extended with the following two aims:
1. to address the specific requirements identified in MyVideos?, which extends NSL into the domain of User Generated Content (UGC), 
2. and to address some of the shortcomings of NSL1.0.

MyVideos? 1.0, described in deliverable D7.9, relies on NSL1.0 and an updated wrapper around a legacy NSL1.0 interpreter, and it has been instrumental in identifying the requirements for NSL1.1. The re-specification of NSL (labeled NSL1.1) has been described in deliverable D7.3, which provided the specs for the reasoner that had to be developed. The more recent MyVideos? 2.0 use-cases (mentioned above and described in deliverable D7.14) rely entirely on NSL1.1 and the OWL-based NSL1.1 interpreter (also called as the Narrative Engine) that has been implemented in TA2.

This section reiterates why OWL has been used to specify NSL 2.0. During the implementation of the reasoner a number of changes (updates) had to be made to the original NSL 1.0 specification. These are listed in section 1.3. Then the reasoner is described in section 1.4.

## References

1. Ursu, M.F, Cook, J.: D5.9: Languages for the Representation of Visual Narratives. Restricted project deliverable in the EU FP6 IST-004124 IP project “NM2: New Media for a New Millennium” (permission required) (2006)
2. Ursu, M.F., Thomas, M., Kegel, I., Williams, D., Tuomola, M., Lindstedt, I., Wright, T., Leurdijk, A., Zsombori, V., Sussner, J., Maystream, U., and Hall, N., 2008, Interactive TV Narratives: Opportunities, Progress and Challenges, ACM Transactions on Multimedia Computing, Communications and Applications, 4 (4) : Article 25, pp. 25:1–25:39.
3. Williams, D., Kegel, I.C., Ursu, M.F., and Leurdijk, A., 2007. Experiments with the production of ShapeShifting? Media: Summary Findings from the Project NM2, in International Conference in Virtual Storytelling, LNCS 4871, Springer-Verlag, pp. 153–166.
4. OWL 2 Web Ontology Language, W3C Recommendation 27 October 2009. http://www.w3.org/TR/owl2-overview/ (last checked on 19/03/2012)
5. Richard Arndt, Raphael Troncy, Steﬀen Staab, Lynda Hardman. 2007. COMM: Designing a Well-Founded Multimedia Ontology for the Web, K. Aberer et al. (Eds.): ISWC/ASWC 2007, LNCS 4825, pp. 30–43, 2007.
6. Tom Copeland: Generating Parsers with JavaCC. Published by Centennial Books, Alexandria, VA. ISBN 0-9762214-3-8.
7. Dave Reynolds: Jena 2 Inference support. http://jena.sourceforge.net/inference/#rules (last checked on 19/03/2012).
8. Steve Harris (Garlik Ltd.), Andy Seaborne (The Apache Software Foundation). 2012. SPARQL 1.1 Query Language, W3C Working Draft 05 January 2012 http://www.w3.org/TR/sparql11-query/ (last checked on 19/03/2012).
9. Paul Gearon, Alexandre Passant, Axel Polleres. 2012. SPARQL 1.1 Update, W3C Working Draft 05 January 2012. http://www.w3.org/TR/sparql11-update/ (last checked on 19/03/2012).