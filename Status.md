NAL-7/8 supported due to MSC heritage.
Basic NAL-1/2/3/4 reasoning is already supported as well, and the corresponding Narsese.

PRIMARY TODO:
- Finish term reductions to lower the syntactic complexity of derivations when possible. (see TermReductions branch)
- Allow some of the NAL-7/8 rules of the MSC part to be used for inference as well (MSC links as belief).
- Support basic NAL-5, at least syllogistic inference, conditional inference is handled by MSC part already.
- With previous point, allow derivations of higher order NAL-8 statements, so that new procedure knowledge can be derived, stored as MSC links between concepts, and thus used effectively.

SECONDARY TODO:
- Add variable support especially in MSC part to learn general procedure knowledge like OpenNARS is able to. (NAL-6)
- Code cleanup: move the print methods to proper places, remove legacy debug fields from ANSNA heritage, print the terms instead.
- Complete NAL implementation to become a full OpenNARS alternative.
- Create a Wiki for MSC, and a wiki for YAN describing how MSC was extended to a full NAL reasoner / NARS.
