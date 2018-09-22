the sentence : The KOTI 's estimated arrival at the port was 19 December , according to VesselFinder , a tracking service .
unfortunatly stanford nlp faild to find the main verb
ROOT-0{CharacterOffsetBeginAnnotation=-1, CharacterOffsetEndAnnotation=-1, PartOfSpeechAnnotation=null, TextAnnotation=ROOT}Typed Dependencies:
[det(KOTI-2, The-1), nmod:poss(arrival-5, KOTI-2), case(KOTI-2, 's-3), amod(arrival-5, estimated-4), nsubj(December-11, arrival-5), case(port-8, at-6), det(port-8, the-7), nmod(arrival-5, port-8), cop(December-11, was-9), nummod(December-11, 19-10), root(ROOT-0, December-11), punct(December-11, ,-12), case(VesselFinder-15, according-13), mwe(according-13, to-14), nmod(December-11, VesselFinder-15), punct(VesselFinder-15, ,-16), det(service-19, a-17), compound(service-19, tracking-18), appos(VesselFinder-15, service-19), punct(December-11, .-20)]

So my plan is start working on experaicned sentence build process. that is keeping all structures in dictionary