## DRAFT
### REMAINING QUESTIONS.
1. Should we keep the following? Titles are not complete. \
   a. Andrews 2007. BehavePlus: Past, Present, Future \
   b. Finney 2002. minimum travel time (I don't think this is used in Behave currently.) \
   c. Andrews 1986. ROS/FL from Point Source (Historically the way it was done.)

2. Modifications - Some modifications may have been made, but I would like feedback. \
   a. Should the Scorch Height category be merged into MORTALITY? \
   b. Should we add van Wagner 1973 about crown scorch II think it went into the crown transition model but maybe it was just Rothermel? \
   c. Are there any articles about foliar moisture that we can add? \
   d. Add Rothermel 1991 to Transition to Crown Fire and Fire Type (in addition to Scott and Reinhardt)? \
   e. Add Scott/Reinhardt 2005 to CROWN? \
   f. Add Brown and Simmerman 1986 to MORTALITY (aspen mortality) \
   g. Should we add the dead and live fuel moisture to SURFACE? _I cannot force the wiki to indent the following._ :( 

      i. Jolly 2005. Fuel model response to live fuel (This was a paper about sensitivity of fire behavior to live fuel moisture before/while dynamic fuel models were added. [I think]) \
      ii. Rothermel 1983 \
      iii. Scott/Burgan 2005 \
      iv. Others?

3. Bold text that is not in the title is generally an addition with a question - **keep, edit, or delete**?

4. For Calculators like Slope, RH, VPD, I picked some NWCG publications that contain calculations the same as or very similar to the ones we used.

5. What references am I missing with the updates we did?

---

The Behave fire behavior modeling system version 7 consists of code derived from decades of scientific research, which is described in the following publications. All of the models included in Behave<sup>7</sup> are listed here, separated by module. Citations are included in the list with full references at the bottom of the page. This list has been adapted from Andrews (2014), which was current through version 5. Additional models and modifications incorporated in versions 6 and 7 have been added.

## SURFACE

| **MODELS** | **REFERENCES** |
| :--- | :--- |
| Surface head fire rate of spread, reaction intensity, <br> characteristic dead fuel moisture, **dead and** live fuel moisture of extinction, <br> **wind and slope factors**, **heat source, head sink** | Rothermel 1972 <br> Albini 1976a <br> Finney 1998 <br> Andrews 2018 |
| Fireline intensity, flame length | Byram 1959 <br> Albini 1976b |
| Surface fire flame residence time ( **for** fireline intensity) | Anderson 1969 |
| Direction of maximum spread | Rothermel 1983 <br> Finney 1998 |
| _**KEEP? DELETE?**_ <br> Spread in direction from ignition point (point source fire) | Andrews 1986 |
| Spread in direction from fire perimeter (normal to perimeter) | Catchpole and others 1982 |
| _**KEEP? DELETE?**_ <br> Flame length based on flaming segment in direction from ignition point⠀⠀⠀⠀⠀⠀ | Andrews 1986 |
| Flame length based on flaming segment perpendicular to perimeter | Catchpole and others 1982 <br> Catchpole and <br> others 1992 |
| Effective wind speed **(combined effect of slope and wind)** | Albini 1976b |
| Wind speed limit _**(delete) function**_  | Rothermel 1972 <br> Andrews and others 2013 |
| Wind adjustment factor | Albini and Baughman 1979 <br> Baughman and Albini 1980 <br> Rothermel 1983 <br> Andrews 2012 |
| Wind speed at 10-meters adjusted to 20-feet | Turner and Lawson 1978 <br> Lawson and Armitage 2008 |
| 13 standard fire behavior fuel models | Rothermel 1972 <br> Albini 1976b <br> Anderson 1982 |
| 40 standard fire behavior fuel models | Scott and Burgan 2005 |
| 18 Mediterranean fuel models, developed in Portugal | Fernandes and others 2009 <br> Fernandes and Guedes 2011 <br> Fernandes and Loureiro 2022 |
| 5 fire behavior fuel models for chaparral and coastal sage, <br> developed in Southern CA | Weiss 1997 |
| Custom fire behavior fuel models | Burgan and Rothermel 1984 <br> Burgan 1987 |
| Dynamic fuel load transfer | Burgan 1979 <br> **Bradshaw and others 1983** <br> Burgan and Rothermel 1984 <br> Andrews 1986 <br> **Jolly 2005** <br> Scott and Burgan 2005 <br> Andrews and others 2006 |
| Combining two fuel models, harmonic mean | Fujioka 1985 |
| Combining two fuel models, 2-dimensional expected spread | Finney 2003 |
| Chaparral special case fuel model | Rothermel and Philpot 1973 <br> Cohen 1986 |
| Palmetto-gallberry special case fuel model | Hough and Albini 1978 |
| Western aspen special case fuel model _(Fire behavior only)_ | Brown and Simmerman 1986 <br> Brown and Debyle 1987 |
| Probability of ignition from firebrand | Schroeder 1969 |
| Elliptical fire size and shape, area, perimeter, **spread distance,** length-to-width ratio | Anderson 1983 <br> Andrews 1986 <br> _**Finney 2002 ??**_ |
| Spotting distance from a burning pile | Albini 1981 |
| Spotting distance from a wind-driven surface fire | Albini 1983a <br> Albini 1983b <br> Chase 1984 <br> Morris 1987 |

## CROWN
| **MODELS** | **REFERENCES** |
| :--- | :--- |
| Critical surface fire intensity **/flame length (transition from surface to crown fire)** | Van Wagner 1977 |
| Transition to crown fire, relationship of surface fire intensity and critical surface ⠀<br> fire intensity | **Van Wagner 1973** <br> Van Wagner 1989 <br> Van Wagner 1993 <br> Finney 1998 <br> Scott and Reinhardt 2001 |
| Crown fire rate of spread, **spread distance,** area, and perimeter | Rothermel 1991 <br> Finney 1998 |
| Critical crown fire rate of spread **(for active crown fire)** | Van Wagner 1977 |
| **WORD DIFFERENTLY** <br> Active crown fire condition, relationship of crown fire rate of spread and critical <br> crown fire rate of spread | Van Wagner 1989 <br> Van Wagner 1993 <br> Finney 1998 <br> Scott and Reinhardt 2001 |
| Fire type: surface, **passive (torching), (delete) conditional crown,** crowning | **Rothermel 1991** <br> Van Wagner 1993 <br> Finney 1998 <br> Scott and Reinhardt 2001⠀⠀⠀ |
| Crown fire flame length | Thomas 1963 |
| Crown fire intensity | Rothermel 1991 <br> Finney 1998 |
| Spotting distance from torching trees | Albini 1979 <br> Chase 1981 |
| Spotting distance from active crown fire | Albini and others 2012 |
| **Foliar Moisture** | **?** | **?** |

## TREE MORTALITY
| **MODELS** | **REFERENCES** |
| :--- | :--- |
| Tree mortality⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ | Ryan and Reinhardt 1988 <br> Ryan and Amman 1994 <br> Reinhardt and Crookston 2003 <br> Wang and others 2007 <br> Hood and others 2007 <br> Keyser and others 2018 ⠀⠀ |
| Western aspen special case fuel model _(Mortality only)_ | Brown and Simmerman 1986 <br> Brown and Debyle 1987 |
| Bark thickness | Ryan and Reinhardt 1988 <br> Reinhardt and Crookston 2003 <br> Wang and others 2007 <br> **Lutes 2026** |
| **Scorch height??** | ? | ? |

## CONTAIN
| **MODELS** | **REFERENCES** |
| :--- | :--- |
| Fire containment ⠀⠀⠀⠀  ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀| Albini and others 1978 ⠀⠀⠀⠀⠀<br> Fried and Fried 1996 <br> Fried and Fried 2010 <br> Finney and others 2025 |
| Fireline Production Rates | Broyles 2013 <br> NWCG 2021 |

## CALCULATORS 
**Add link to Firefighter Math???**
| CALCULATOR | **MODELS** | **REFERENCES** |
| :--- | :--- | :--- |
| Probability of Ignition | Probability of ignition from firebrand⠀⠀⠀⠀⠀⠀ | Schroeder 1969 |
| 1-Hour Fuel Moisture | Fine Dead Fuel Moisture <br> (Reference Fuel Moisture and  <br> Correction) | Rothermel 1983 |
| Slope from Map Measurements | Calculate using Map Distance, <br> Contour Interval, # Contours  | As described in NWCG 2016⠀ |
| Vapor Pressure Deficit | Calculate using Temperature and <br> Relative Humidity  | As described in <br> Sellers 1965 |
| Relative Humidity | Calculate using Dry Bulb and <br> Wet Bulb Temperature | As described in <br> Schroeder and Buck (1970) |
| Safe Separation Distance <br> & Safety Zone Size | Calculate using Wind Speed, Slope, <br> Burn Conditions, Vegetation Height. <br> Includes both radiant and convective <br> heating | Butler 2014 <br> Campbell & others 2016 <br> Campbell & others 2022 <br> Jimenez 2023 |


### References cited in the tables above
---
> [!NOTE]
> **Web Links:** We provide open-source links to reference documents when possible, which includes all documents from the USDA Forest Service. Older documents may not be available online. The link name tells you the document's source.<br>
> [DOI](https://www.doi.org/) Articles by US federal scientists that are published in scientific journals are generally open source and linked via the Digital Object Identifier (DOI).<br>
> [Fire Lab](https://research.fs.usda.gov/firelab) is the Missoula Fire Sciences Laboratory, which is part of the USDA Forest Service.<br>
> [FMT](https://www.fs.usda.gov/managing-land/fire/fire-management-today), or Fire Management Today, is a quarterly, peer reviewed publication by the USDA Forest Service.<br>
> [Frames](https://www.frames.gov/), supported by USFS and the University of Idaho, hosts a Resource Catalog. It contains some publications not housed in TreeSearch.<br>
> [IAFSS](https://iafss.org/) is the International Association for Fire Safety Science, comprised of fire scientists and engineers, which focuses on research and education in structure and wildland fire safety science.<br>
> [JFSP](https://www.firescience.gov/ords/prd/jf_jfsp/r/jfspublic/home), the Joint Fire Science Program, funds research and supports managers in efforts to improve understanding of wildland fire, fuel, and fire-impacted ecosystems.<br>
> [NTDP](https://www.fs.usda.gov/t-d/) is the National Technology and Development Center, which is part of the USDA Forest Service.<br>
> [NWCG](https://www.nwcg.gov/), the National Wildfire Coordinating Group, provides national leadership to enable interoperable wildland fire operations among federal, state, local, Tribal, and territorial partners.<br>
> [R<sup>G<sup>](https://www.researchgate.net/) or ResearchGate, is a website for scientists, many of whom upload publications for easier access.<br>
> [TreeSearch](https://research.fs.usda.gov/products/publications) is the US Forest Service publication archive for science syntheses and peer reviewed publications.<br>
> _**Note:** Articles in foreign languages can be translated using AI or a web browser._<br>

---
Albini, Frank A. 1976a. Computer-based models of wildland fire behavior: a user's manual. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 68 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_1976_FIREMOD.pdf)

Albini, Frank A. 1976b. Estimating wildfire behavior and effects. Gen. Tech. Rep. INT-30. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 97 p. [TreeSearch](https://research.fs.usda.gov/treesearch/29574)

Albini, Frank A. and others. 1978. Mathematical analysis of forest fire suppression. Res. Pap. INT-207. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 19 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_etal_1978_INT-RP-207_ocr.pdf)

Albini, Frank A. 1979. Spot fire distance from burning trees -- a predictive model. Gen. Tech. Rep. INT-56. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 73 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_1979_INT-GTR-056.pdf)

Albini, Frank A. 1981. Spot fire distance from isolated sources -- extensions of a predictive model. Res. Note. INT-RN-309. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 11 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_1981_INT-RN-309.pdf)

Albini, Frank A. 1983a. Potential spotting distance from wind-driven surface fires. Res. Pap. INT-309. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 27 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_1983_INT-RP-309.pdf)

Albini, Frank A. 1983b. Transport of firebrands by line thermals. Combustion Science and Technology. 32: 277-288. [DOI: 10.1080/00102208308923662](https://doi.org/10.1080/00102208308923662)

Albini, Frank A.; Alexander, Martin E.; Cruz, Miguel G. 2012. A mathematical model for predicting the maximum potential spotting distance from a crown fire. International Journal of Wildland Fire. 21(5): 609-627. [DOI: 10.1071/WF11020](https://doi.org/10.1071/WF11020)

Albini, Frank A.; Baughman, Robert G. 1979. Estimating windspeeds for predicting wildland fire behavior. Res. Pap. INT-221. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 12 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_and_Baughman_1979_INT-RP-221.pdf)

Albini, Frank A.; Brown, James K. 1978. Predicting slash depth for fire modeling. Res. Pap. INT-206. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 22 p. [Frames](https://www.frames.gov/catalog/14115)

Albini, Frank A.; Korovin, G. N.; Gorovaya, E. H. 1978. Mathematical analysis of forest fire suppression. Res. Pap. INT-207. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 19 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Albini_etal_1978_INT-RP-207.pdf)

Anderson, Hal E. 1969. Heat transfer and fire spread. Res. Pap. INT-69. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 20 p. [TreeSearch](https://research.fs.usda.gov/treesearch/40489)

Anderson, Hal E. 1982. Aids to determining fuel models for estimating fire behavior. Gen. Tech. Rep. INT-122. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 22 p. [TreeSearch](https://doi.org/10.2737/INT-GTR-122)

Anderson, Hal E. 1983. Predicting wind-driven wild land fire size and shape. Res. Pap. INT-305. Ogden, Utah: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 26 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Anderson_1983_INT-RP-305.pdf)

Andrews, Patricia L. 1986. BEHAVE: fire behavior prediction and fuel modeling system--BURN Subsystem, Part 1. Gen. Tech. Rep. INT-194. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Research Station. 130 p. [TreeSearch](https://doi.org/10.2737/INT-GTR-194)

_**KEEP? DELETE?**_ <br> Andrews, Patricia L. 2007. BehavePlus fire modeling system: past, present, and future. In: Proceedings of Seventh Symposium on Fire and Forest Meteorology; 2007 October 23-25; Bar Harbor, ME. Boston, MA: American Meteorological Society. 13 p. [TreeSearch](https://research.fs.usda.gov/treesearch/31549)

Andrews, Patricia L. 2012. Modeling wind adjustment factor and midflame wind speed for Rothermel's surface fire spread model. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 39 p. [TreeSearch](https://doi.org/10.2737/RMRS-GTR-266)

Andrews, Patricia L. 2014. Current status and future needs of the BehavePlus Fire Modeling System. International Journal of Wildland Fire. 23(1): 21-33. [DOI: 10.1071/WF12167](https://doi.org/10.1071/WF12167)

Andrews, Patricia L. 2018. The Rothermel surface fire spread model and associated developments: A comprehensive explanation. Gen. Tech. Rep. RMRS-GTR-371. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 121 p. [TreeSearch](https://doi.org/10.2737/RMRS-GTR-371)

Andrews, Patricia L.; Anderson, Stuart A.J.; Anderson, Wendy R. 2006. Evaluation of a dynamic load transfer function using grassland curing data. In: Andrews, Patricia L.; Butler, Bret W., comps. Fuels management-how to measure success: Conference Proceedings. 2006 March 28-30; Portland, OR. Proc. RMRS-P-41. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 381-394. [TreeSearch](https://research.fs.usda.gov/treesearch/25963)

Andrews, Patricia L.; Cruz, Miguel G.; Rothermel, Richard C. 2013. Examination of the wind speed limit function in the Rothermel surface fire spread model. International Journal of Wildland Fire. 22(7): 959-969. [DOI: 10.1071/WF12122](https://doi.org/10.1071/WF12122)

Baughman, Robert G.; Albini, Frank A. 1980. Estimating midflame windspeeds. In: Martin, R.E.; Edmonds, R.L.; Faulkner, D.A.; Harrington, J.B.; Fuquay, D.M.; Stocks, B.J.; Barr, S., eds. Proceedings of the Sixth Conference on Fire and Forest Meteorology; 1980 April 22-24; Seattle, WA. Washington DC: Society of American Foresters: 88-92. [Frames](https://www.frames.gov/documents/behaveplus/publications/Baughman_and_Albini_1980_EstMidflamWind.pdf)

Bradshaw, Larry S.; Deeming, John E.; Burgan, Robert E.; Cohen, Jack D., comps. 1983. The 1978 National Fire-Danger Rating System: technical documentation. Gen. Tech. Rep. INT-169. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 44 p. [Treesearch](https://doi.org/10.2737/INT-GTR-169)

_**KEEP? DELETE?**_ <br> Brown, James K. 1974. Handbook for inventorying downed woody material. Gen. Tech. Rep. INT-16. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 24 p. [Treesearch](https://research.fs.usda.gov/treesearch/28647)

Brown, James K.; Debyle, Norbert V. 1987. Fire damage, mortality, and suckering in aspen. Canadian Journal of Forest Research. 17(9): 1100-1109. [DOI: 10.1139/x87-168](https://doi.org/10.1139/x87-168)

Brown, James K.; Simmerman, Dennis G. 1986. Appraising fuels and flammability in western aspen: a prescribed fire guide. Gen. Tech. Rep. INT-205. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Research Station. 48 p. [DOI: 10.2737/INT-GTR-205](TreeSearch)

Broyles, George. 2011. Fireline Production Rates. 1151 1805-SDTDC. San Dimas, CA: U.S. Department of Agriculture, Forest Service, San Dimas Technology and Development Center. 19 p. [NTDP](https://www.fs.usda.gov/t-d/pubs//pdf/11511805.pdf)

Burgan, Robert E. 1979. Estimating live fuel moisture for the 1978 National Fire Danger Rating System. Res. Pap. INT-226. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 16 p. [TreeSearch](https://research.fs.usda.gov/download/treesearch/29615.pdf)

Burgan, Robert E. 1987. Concepts and interpreted examples in advanced fuel modeling. Gen. Tech. Rep. INT-238. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Research Station. 40 p. [TreeSearch](https://doi.org/10.2737/INT-GTR-238)

Burgan, Robert E.; Rothermel, Richard C. 1984. BEHAVE: fire behavior prediction and fuel modeling system -- FUEL subsystem. Gen. Tech. Rep. INT-167. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 110 p. [TreeSearch](https://doi.org/10.2737/INT-GTR-167)

Butler, B.W. 2014. Wildland firefighter safety zones: A review of past science and summary of future needs. International Journal of Wildland Fire. 23(3): 295–308. [TreeSearch](https://doi.org/10.1071/WF13021)

Byram, George M. 1959. Combustion of forest fuels. In: Davis, Kenneth P. Forest fire control and use. New York, NY: McGraw-Hill Book Co.: chapter 3. [Frames](https://www.frames.gov/documents/behaveplus/publications/Byram_1959_CombustionOfForestFuels.pdf)

Campbell, M.J.; Dennison, P.E.; Butler, B.W. 2016. Safe separation distance score: A new metric for evaluating wildland firefighter safety zones using lidar. International Journal of Geographical Information Science. 31(7): 1448–1466 [DOI: 10.1080/13658816.2016.1270453](https://doi.org/10.1080/13658816.2016.1270453)

Campbell, M.J.; Dennison, P.E.; Thompson, M.P.; Butler, B.W. 2022. Assessing potential safety zone suitability using a new online mapping tool. Fire. 5(1): 5. [DOI: 10.3390/fire5010005](https://doi.org/10.3390/fire5010005)

Catchpole, E. A.; de Mestre, N. J.; Gill, A. M. 1982. Intensity of fire at its perimeter. Australian Forestry Research. 12: 47-54. (_Not Available Online_)

Catchpole, E. A.; Alexander, M. E.; Gill, A. M. 1992. Elliptical-fire perimeter- and area-intensity distributions. Canadian Journal of Forest Research. 22: 968-972. [DOI: 10.1139/x92-129](https://doi.org/10.1139/x92-129)

Chase, Carolyn H. 1981. Spot fire distance equations for pocket calculators. Res. Note. INT-310. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 21 p. [Frames](https://www.frames.gov/documents/behaveplus/publications/Chase_1981_INT-RN-310_ocr.pdf)

Chase, Carolyn H. 1984. Spotting distance from wind-driven surface fires -- extensions of equations for pocket calculators. Res. Note. INT-349. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 21 p. [Google Play](https://play.google.com/store/books/details/Carolyn_H_Chase_Spotting_Distance_from_Wind_driven?id=Z6Lnetq3x-EC)

Cohen, Jack D. 1986. Estimating fire behavior with FIRECAST: user's manual. Gen. Tech. Rep. PSW-90. Berkeley, CA: U.S. Department of Agriculture, Forest Service, Pacific Southwest Forest and Range Experiment Station. 11 p. [TreeSearch](https://doi.org/10.2737/PSW-GTR-90)

Fernandes, Paulo and Guedes, Cláudia. 2011. Fichas-tipo das relações entre o fogo e a floresta Portuguesa (_Standard sheets on the relationship
between fire and the Portuguese forest_). Vila Real, Portugal. Universidade de Trás-os-Montes e Alto Douro. 9 p. (English translation available on ResearchGate) [R<sup>G<sup>](https://www.researchgate.net/publication/267712264_Fichas-tipo_das_relacoes_entre_o_fogo_e_a_floresta_Portuguesa)

Fernandes, Paulo and Loureiro, Carlos. 2022. Modelos de combustível florestal para Portugal - Documento de referência, versão de 2021 (_Forest fuel models for Portugal - Technical Report_). Vila Real, Portugal. Universidade de Trás-os-Montes e Alto Douro. 15 p. [R<sup>G<sup>](https://www.researchgate.net/publication/357812218_Modelos_de_combustivel_florestal_para_Portugal_-_Documento_de_referencia_versao_de_2021)

Fernandes, Paulo M. and others. 2009. Modelos de combustível florestal para Portugal (_Forest Fuel Models for Portugal_). In: Sociedade Portuguesa de Ciências Florestais. Actas do 6º Congresso Florestal Nacional: A Floresta num Mundo Globalizado; 2009 Outubro 6–9; Ponta Delgada, Açores, Portugal. Lisboa, Portugal: Sociedade Portuguesa de Ciências Florestais: 348-354. [R<sup>G<sup>](https://www.researchgate.net/publication/261708410_Modelos_de_Combustivel_Florestal_para_Portugal)

Finney, Mark A. 1998. FARSITE: Fire Area Simulator-model development and evaluation . Res. Pap. RMRS-RP-4, Revised 2004, Ogden, UT: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 47 p. [TreeSearch](https://doi.org/10.2737/RMRS-RP-4)

Finney, Mark A. 2002. Fire growth using minimum travel time methods. Canadian Journal of Forest Research. 32: 1420-1424. [DOI: 10.1139/x02-068](https://doi.org/10.1139/x02-068)

Finney, Mark A. 2003. Calculation of fire spread rates across random landscapes. International Journal of Wildland Fire. 12: 167-174. [DOI: 10.1071/WF03010](https://doi.org/10.1071/WF03010)

Finney, Mark A. and others. 2025. A generalized wildfire containment algorithm. Ecological Modelling. 505: 111134. [TreeSearch](https://research.fs.usda.gov/download/treesearch/69196.pdf)

Fried, Jeremy S.; Fried, Burton D. 1996. Simulating wildfire containment with realistic tactics. Forest Science. 42(3): 267-281. [DOI: 10.1093/forestscience/42.3.267](https://doi.org/10.1093/forestscience/42.3.267)

Fried, Jeremy S.; Fried, Burton D. 2010. A foundation for initial attack simulation: the Fried and Fried fire containment model. Fire Management Today. 70(2): 44-47. [FMT](https://www.fs.usda.gov/sites/default/files/legacy_files/fire-management-today/70-2.pdf)

Fujioka, Francis M. 1985. Estimating wildland fire rate of spread in a spatially nonuniform environment. Forest Science. 31(1): 21-29. [TreeSearch](https://research.fs.usda.gov/treesearch/47782)

Hood, Sharon M.; McHugh, Charles; Ryan, Kevin C.; Reinhardt, Elizabeth; Smith, Sheri. 2007. Evaluation of a post-fire tree mortality model for western U.S. conifers. International Journal of Wildland Fire. 16: 679-689. [TreeSearch](https://research.fs.usda.gov/treesearch/29490)

Hough, Walter A.; Albini, Frank A. 1978. Predicting fire behavior in palmetto-gallberry fuel complexes. Res. Pap. SE-174. Asheville, NC: U.S. Department of Agriculture, Forest Service, Southeastern Forest Experiment Station. 44 p. [TreeSearch](https://research.fs.usda.gov/treesearch/45139)

Jimenez, Dan. 2023. The Safe Separation Distance Evaluator: Is my safety zone big enough? Science You Can Use (in 5 Minutes), February 2023. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 2 p. [TreeSearch](https://research.fs.usda.gov/treesearch/65919)

_**KEEP? DELETE?**_ <br>Jolly, William M. 2005. Sensitivity of a fire behavior model to changes in live fuel moisture. In: Proceedings of the Sixth Symposium on Fire and Forest Meteorology; 2005 October 25-27; Canmore, AB, Canada. Boston, MA: American Meteorological Society. 5 p. [R<sup>G<sup>](http://researchgate.net/publication/252350312_J21_Sensitivity_of_a_fire_behavior_model_to_changes_in_live_fuel_moisture)

Keyser, Tara L. and others. 2018. Short-term stem mortality of 10 deciduous broadleaved species following prescribed burning in upland forests of the Southern US. International Journal of Wildland Fire. 27:42-51. [DOI: 10.1071/WF17058](https://doi.org/10.1071/WF17058)

Lawson, Bruce D.; Armitage, O. Brad. 2008. Weather guide for the Canadian forest fire danger rating system. Edmonton, AB, Canada: National Resources Canada, Canadian Forest Service, Northern Forestry Centre. 73 p. [R<sup>G<sup>](https://www.researchgate.net/publication/265224873_Weather_Guide_Canadian_Forest_Fire_Danger_Rating_System_for_the)

_**UPDATED TO CURRENT**_ <br> Lutes, Duncan C. 2026. FOFEM 6.9.4 User's Guide. Unpublished report on file at: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station, Missoula, MT. 66 p. [Fire Lab](https://research.fs.usda.gov/sites/default/files/2026-06/firelab-fofem_6.9.4_user_guide.pdf)

Morris, Glen A. 1987. A simple method for computing spotting distances from wind-driven surface fires. Res. Note. INT-374. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Research Station. 6 p. [FRAMES](https://www.frames.gov/documents/behaveplus/publications/Morris_1987_INT-RN-374.pdf)

_**KEEP? DELETE? (Not Mentioned?)**_ <br> National Wildfire Coordinating Group. 2004. Fireline Handbook. PMS 410-1. Boise, ID. [NWCG](https://gacc.nifc.gov/swcc/dc/nmadc/dispatch_logistics/dispatch/documents/2014%20Wildland%20Fire%20Incident%20Management%20Field%20Guide.pdf)

_**KEEP? DELETE? (Not Mentioned?)**_ <br> National Wildfire Coordinating Group. 2004. Fireline Handbook, Part B. Fire Behavior. PMS 410-2. Boise, ID. [NWCG](https://gacc.nifc.gov/oncc/docs/appendixB.pdf)

National Wildfire Coordinating Group. 2016. Basic Land Navigation. PMS 475. Boise, ID. 172 p. [NWCG](https://fs-prod-nwcg.s3.us-gov-west-1.amazonaws.com/s3fs-public/publication/pms475.pdf)

National Wildfire Coordinating Group Fuels Management Committee. 2021. Fireline Production Tables. PMS 210 (Discontinued). Boise, ID. 172 p. [NTDP](https://www.fs.usda.gov/t-d/nwcg/files/NWCG_production_tables_2021.pdf)

Reinhardt, Elizabeth D.; Crookston, Nicholas L. 2003. The Fire and Fuels Extension to the Forest Vegetation Simulator. Gen. Tech. Rep. RMRS-GTR-116. Ogden, UT: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 209 p. [TreeSearch](https://research.fs.usda.gov/treesearch/5593)

Rothermel, Richard C. 1972. A mathematical model for predicting fire spread in wildland fuels. Res. Pap. INT-115. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 40 p. [TreeSearch](https://research.fs.usda.gov/treesearch/32533)

Rothermel, Richard C. 1983. How to predict the spread and intensity of forest and range fires. Gen. Tech. Rep. INT-143. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Forest and Range Experiment Station. 161 p.  [TreeSearch](https://research.fs.usda.gov/treesearch/24635)

Rothermel, Richard C. 1991. Predicting behavior and size of crown fires in the Northern Rocky Mountains. Res. Pap. INT-438. Ogden, UT: U.S. Department of Agriculture, Forest Service, Intermountain Research Station. 46 p. [TreeSearch](https://research.fs.usda.gov/treesearch/26696)

Rothermel, Richard C.; Philpot, Charles W. 1973. Predicting changes in chaparral flammability. Journal of Forestry. 71(10): 640-643. [TreeSearch](https://research.fs.usda.gov/treesearch/48635)

Ryan, Kevin C.; Amman, Gene D. 1994. Interactions between fire-injured trees and insects in the greater Yellowstone area. In: Despain, Don G., ed. Plants and their environments: Proceedings of the first biennial scientific conference on the Greater Yellowstone Ecosystem; 1991 September 16-17; Yellowstone National Park, WY. Technical Report NPS/NRYELL/NRTR. Denver, CO: U.S. Department of the Interior, National Park Service, Natural Resources Publication Office. 259-271. [R<sup>G</sup>](https://www.researchgate.net/publication/43410145_Insect_Infestation_of_Fire-Injured_Trees_in_the_Greater_Yellowstone_Area)

Ryan, Kevin C.; Reinhardt, Elizabeth D. 1988. Predicting post fire mortality of seven western conifers. Canadian Journal of Forest Research 18: 1291-1297. [DOI: 10.1139/x88-199](https://cdnsciencepub.com/doi/10.1139/x88-199)

Schroeder, Mark J. 1969. Ignition probability. Unpublished report on file at: U.S. Department of Agriculture, Forest Service, Rocky Mountain Forest and Range Experiment Station, Fort Collins, CO, 26 p. [FRAMES](https://www.frames.gov/documents/behaveplus/publications/Schroeder_1969_OR2106-1.pdf)

Schroeder, Mark J., & Buck, Charles C. (1970). Fire weather: A guide for application of meteorological information to forest fire control operations (Agriculture Handbook 360). U.S. Department of Agriculture, Forest Service. 229 p. [NWCG](https://www.nwcg.gov/publications/pms425-1/fire-weather-pms-425-1)

_**KEEP? DELETE?**_  <br> Scott, Joe H.; Burgan, Robert E. 2005. Standard fire behavior fuel models: a comprehensive set for use with Rothermel's surface fire spread model. Gen. Tech. Rep. RMRS-GTR-153. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 72 p. [TreeSearch](https://research.fs.usda.gov/treesearch/9521)

Scott, Joe H.; Reinhardt, Elizabeth D. 2001. Assessing crown fire potential by linking models of surface and crown fire behavior. Res. Pap. RMRS-RP-29. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 59 p. [TreeSearch](https://doi.org/10.2737/RMRS-RP-29)

Scott, Joe H.; Reinhardt, Elizabeth D. 2005. Stereo photo guide for estimating canopy fuel characteristics in conifer stands. Gen. Tech. Rep. RMRS-GTR-145. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station. 49 p. [TreeSearch](https://research.fs.usda.gov/treesearch/8473)

Sellers, William D. 1965. Physical Climatology. Chicago, IL. The University of Chicago Press. 272 p. (_Not Available Online_)

Thomas, Philip H. 1963. The size of flames from natural fires. In: Proceedings, 9th International Symposium on Combustion; 1962; Ithaca, NY: Academic Press: 844-859. [IAFSS](https://publications.iafss.org/publications/frn/497/-1)

Turner, Jack A.; Lawson, Bruce D. 1978. Weather in the Canadian Forest Fire Danger Rating System: a user guide to national standards and practices. Inf. Rep. BC-X-177. Victoria, BC, Canada: Canadian Forest Service, Pacific Forestry Centre. 40 p. (_Not Available Online_)

Van Wagner, Charles E. 1973. Height of crown scorch in forest fires. Canadian Journal of Forest Research 3(3): 373-378. [DOI: 10.1139/x73-055](https://cdnsciencepub.com/doi/10.1139/x73-055)

Van Wagner, Charles E. 1977. Conditions for the start and spread of crown fire. Canadian Journal of Forest Research. 7(1): 23-34. [DOI: 10.1139/x77-004](https://cdnsciencepub.com/doi/10.1139/x77-004)

Van Wagner, Charles E. 1989. Prediction of crown fire behavior in conifer stands. In: MacIver, D. C.; Auld, H.; Whitewood, R., eds. Proceedings of the 10th Conference on Fire and Forest Meteorology; 1989 April 17-21, 1989; Ottawa, ON. Canada: Environment Canada, Forestry Canada: 207-212. (_Not Available Online_)

Van Wagner, Charles E. 1993. Prediction of crown fire behavior in two stands of jack pine. Canadian Journal of Forest Research. 23(3): 442-449. [DOI: 10.1139/x77-004](https://cdnsciencepub.com/doi/10.1139/x77-004)

Wang, G. Geoff; Wangen, Steve; Reinhardt, Elizabeth; Waldrop, Thomas A.; Outcalt, Kenneth W.; Walker, Joan L.: Brockway, Dale G.; Haywood, James D.; Hiers, J. Kevin. 2007. Modify FOFEM for use in the Coastal Plain Region of the Southeastern US. Program Report 5-4-3-06. Joint Fire Science Program. 78 p. [JFSP](https://www.firescience.gov/ords/prd/jf_jfsp/file/getfile/FINAL_REPORT/282)

Weise, David. 1997. Fuel modeling efforts for chaparral. California Fuels Committee, Resource Management: The Fire Element; Spring/Summer 1997. 2 p.  (_Not Available Online_)


