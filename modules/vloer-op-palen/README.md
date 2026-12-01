# Bedrijfsvloer op palen (FEM, ponskop, stroken, pons, krimp)

*Pile-supported industrial floor: Open FEM Studio calculates a floor patch including its
edge, as a flat slab, with drop panels, with thickened strips, or a combination. The sheet
shows the distribution of forces (m_x, m_y, m_xy and the deflection), designs the
reinforcement at nine or ten points with the three-layer model, checks the crack width
under the frequent combination, and states what the calculation model is. It also gives
the moments per zone (linear, and on the physically non-linear distribution), the complete
reinforcement around a pile in 3D, the pile reactions, punching shear at the interior, edge
and corner pile, and shrinkage.*

Een betonvloer op palen in een regelmatig raster. Open FEM Studio rekent een stuk vloer
met de vloerrand als plaatmodel; het blad maakt het model, toont de krachtsverdeling,
rekent op negen of tien punten de wapening met het drielagenmodel en de scheurwijdte, en
geeft de paalreacties, de pons en wat krimp betekent voor een lange vloer zonder voeg. De
plaat, het drielagenmodel en de scheurwijdte komen uit Open FEM Studio; het blad heeft geen
eigen rekenkern voor de plaat. De ponstoets en de toets per zone zijn formules in het blad.
Vraagt een app met de blokken `@fem` en `@kern` en Open FEM Studio 2026.46.3 of nieuwer
(app 2026.48.1).

## Het rekenmodel

**Wat er gerekend is.** De krachtsverdeling komt uit een **lineair-elastische**
plaatberekening (`solve_open_fem_3d`): vierhoekige schaalelementen (MITC4,
Mindlin-Reissner, dus met dwarskrachtvervorming), met de ongescheurde stijfheid
E_cm·t³/12 per plaat en ν = 0,2. Geometrisch lineair en fysisch lineair: scheurvorming,
vloeien en de herverdeling daardoor zitten niet in de krachtsverdeling. Het blad zegt
dat op het scherm en op papier.

**Controle fysisch niet-lineair (GL+FNL).** Kies bij **Krachtsverdeling in het
rekenmodel** de controle fysisch niet-lineair, dan rekent Open FEM Studio (2026.46.3 of
nieuwer) dezelfde vloer ook met `compute_plate_analysis`: geometrisch lineair, fysisch
niet-lineair, met beton volgens NEN-EN 1992-1-1 3.1.5, B500B en trekverstijving per
richting (7.4.3, β = 0,5 bij langdurende en 1,0 bij kortdurende belasting: dezelfde keuze
als voor de scheurwijdte). De netten en de bijleg boven de palen zijn de wapeningslagen.
De bijleg ligt in beide richtingen over de kolomstrook, een half veld breed. Het model
heeft dezelfde palen (veer k, de paalkop als vierkant steunvlak met dezelfde oppervlakte),
dezelfde vier belastinggevallen en dezelfde maas als het lineaire model. Er zijn vijf
combinaties: drie UGT en karakteristiek en frequent bij volle belasting.

Ponskoppen en stroken zijn zones met hun eigen dikte en eigen gewicht (FEM Studio rekent
het eigen gewicht per zone). Het blad legt een raster over de randen van koppen en
stroken rond elke paal en geeft elk vak de dikte in zijn midden. Alleen de vakken die
dikker zijn dan de vloer worden een zone, zodat zones nooit overlappen. Een zone rekent
als dikkere plaat in hetzelfde middenvlak: de excentriciteit door de vlakke bovenkant is
verwaarloosd, en de netten liggen op hun dekking tot de onder- en bovenkant van de zone.
Loopt het ondernet in werkelijkheid recht door, dan is de nuttige hoogte voor trek onder
in de zone overschat. De bijleg onder in de stroken ligt langs de strook.

Uit het antwoord volgen:

- **draagvermogen**: γ_s = 1,15 maal de grootste benutting over de UGT-combinaties, of
  maal 1/λ als een combinatie de volle last niet haalt. FEM Studio rekent de benutting
  tegen M_u met f_yk en f_cm (`rekenwijze.steel`, `rekenwijze.concrete`); met γ_s staat de
  toets op de rekenwaarde van het staal (M_Rd ≈ M_u/γ_s voor een doorsnede waarin het
  staal maatgevend is). Dit is een keuze van het blad, geen uitkomst van FEM Studio;
- **staalspanning** onder de karakteristieke combinatie, getoetst aan 0,8·f_yk (7.2(5));
- **doorbuiging** van de gescheurde vloer, karakteristiek en zonder kruip, naast die van
  het lineaire model;
- **wapening per zone op de niet-lineaire verdeling**: het blad vraagt met `strips_mm` per
  richting twaalf lijnen dwars op de wapening en krijgt per combinatie het gemiddelde
  moment over elke lijn. Per zone (binnenveld midden- en kolomstrook, randveld, hoekveld,
  boven de binnenpaal, op de paallijn, boven de eerste binnenpaal, boven de randpaal naast
  de hoek, en met een strook of verdikking die zelf) volgt de omhullende over de drie
  UGT-combinaties, in de maatgevende richting, en daaruit A_s,nodig = m_Ed/(0,9·d·f_yd)
  tegen de gekozen wapening. De tabel staat er alleen als alle vijf combinaties de volle
  last halen: FEM Studio geeft de stroken per geconvergeerde combinatie.

De wapening per punt (drielagenmodel) blijft op de lineaire krachtsverdeling. De
niet-lineaire verdeling hoort bij de gekozen wapening: verandert die, dan verandert de
verdeling mee.

FEM Studio stopt bij het eerste punt dat het vloeicriterium (Johansen) haalt, zonder
plastische herverdeling. Naast een paal is dat een lokale piek die met een fijnere maas
hoger uitvalt. De benutting is daarom een veilige ondergrens van het draagvermogen bij
deze maas, geen oordeel dat los van de maas geldt. "Haalt de volle last niet" betekent
dat de eerste doorsnede haar grens bereikt, niet dat de vloer bezwijkt. De getoonde
benutting is het grootste over de integratiepunten; aan de rand van een element naast
het steunvlak kan hij al hoger zijn. Het blad noemt ook de plek van de grootste benutting
en van de grootste staalspanning boven.

De varianten `fnl`, `fnl-ponskop` en `fnl-alles` (ponskop en stroken in x en y) in de
testgegevens bewaken dit, met Open FEM Studio 2026.46.3. Met de standaardinvoer
(langdurend, β = 0,5) haalt de vlakke plaat in FNL λ = 0,95 (UC 1,15/0,95 = 1,21), tegen
0,98 met het drielagenmodel op de lineaire momenten. Met ponskop λ = 0,99 (UC 1,16), met
ponskop en stroken een benutting van 0,67 (UC 0,78) en de wapening per zone op 0,54.

Open FEM Studio 2026.48.1 middelt het bezwijkcriterium naast een steunvlak over het
steunvlak plus 2d. Gemeten met die versie haalt de vlakke plaat de volle last (benutting
0,61); in de combinaties die ook met 2026.46.3 convergeren zijn de momenten, de
staalspanning, de doorbuiging en de paalreacties gelijk. De app levert 2026.46.3 mee.

**Wat lineair-elastisch betekent.** De wapening op de elastische momenten is een
evenwichtsstelsel en daarmee een veilige verdeling, maar de pieken boven de palen zijn
hoger en de veldmomenten lager dan in een gescheurde vloer. De doorbuiging is die van de
ongescheurde plaat zonder kruip: een ondergrens.

**Geometrie.** Een vloer van n × n velden (3 tot 5, standaard 4) met de vloerrand rondom:
hoekvelden, randvelden en binnenvelden; de buitenste paalrij ligt a_r binnen de rand
(standaard 0,3 m). Te combineren: een vlakke plaat, een ponskop boven elke paal
(vierkant, breedte b_k, dikte t_k) en versterkte stroken over de paalrijen in x, in y of
beide (breedte b_s, dikte t_s). De bovenkant is vlak; platen van verschillende dikte
liggen tegen elkaar, delen hun knopen en hebben hetzelfde middenvlak (geen
excentriciteit). De maas is L/12, grover als het raster anders meer dan 8000 knopen
krijgt (het blad waarschuwt boven L/8).

**Palen.** Een paal is een lineaire veer k, gelijk verdeeld over de knopen binnen de
paalkop; de rand van de kop is een rasterlijn. Een paal die trekt, blijft meedoen: het
blad meldt het als de kleinste paalreactie negatief is. De vloerrand is vrij.

**Belastingen en combinaties.** Vier belastinggevallen: eigen gewicht (25 kN/m³ maal de
dikte ter plaatse), afwerking, en het veranderlijke deel op de velden van schaakbord 1 en
van schaakbord 2. Afwerking en schaakbord rekent FEM Studio met 1 kN/m²; de combinaties
zijn sommen daarvan, zodat een andere last niet opnieuw gerekend hoeft te worden:

- UGT bij volle belasting en bij elk schaakbord, met de factoren van de gevolgklasse uit
  de projectgegevens (6.10a, opslag ψ0 = 1,0);
- frequent, G + ψ1·Q met ψ1 = 0,9 (opslag), bij volle belasting en bij elk schaakbord,
  voor de scheurwijdte;
- karakteristiek, voor de doorbuiging.

## Wat het blad toont

**Krachtsverdeling.** Op papier m_x en m_y bij volle belasting als kleurvlak naast
elkaar, met de punten van de wapeningsberekening erin. Op het scherm een 3D-beeld van
m_x, m_y, m_xy of de doorbuiging, bij de combinatie naar keuze (UGT vol, UGT schaakbord 1
of 2, frequent); de uitersten per geval en combinatie staan in het `@fem`-blok.

**Wapening per punt, met het drielagenmodel** (`solve_native_fem`, `threeLayer`). Per
punt gaan m_x, m_y en m_xy uit het FEM-model erin; eruit komt de benodigde wapening per
richting onder en boven, met de toets van het beton in de buitenlagen, tegen de aanwezige
wapening (de netten, de bijleg boven waar die ligt, de bijleg onder in een strook). De
punten, in de richting met de grootste paalafstand:

1. binnenveld, midden;
2. binnenveld op de paallijn (de kolomstrook in het veld; in de strook als die er is);
3. binnenpaal, naast de paalkop (in de ponskop of de strook als die er is);
4. randveld, midden;
5. randveld op de paallijn;
6. randstrook langs de vrije rand;
7. hoekveld, midden;
8. hoekveld op de diagonaal bij de eerste binnenpaal: hier is het wringend moment groot;
9. randpaal, naast de paalkop;
10. naast de ponskop of de dwarse strook bij de binnenpaal, in de dunnere plaat (alleen
    als er een verdikking is).

De buitenlagen liggen om het hart van de twee staaflagen van een net: 2·a dik, met a de
afstand van dat hart tot het vlak, en de arm z = t − a_onder − a_boven. Per buitenlaag
volgt de wapening uit NEN-EN 1992-1-1 bijlage F; het beton tegen f_cd (ongescheurd) of
0,6·ν′·f_cd (gescheurd), met ν′ = 1 − f_ck/250. Per punt drie UGT-combinaties (vol en
beide schaakborden); de tabel geeft de momenten van de maatgevende en de grootste
benodigde wapening. In een strook telt het net mee naar zijn arm. Punt 10 ligt op de rand
van een verdikking, waar FEM Studio de momenten per plaat van één kant middelt: daar telt
de grootste van de waarde op de rand en de waarde die vanuit de dunnere plaat (op 1, 2 en
3 mazen) naar de rand is doorgetrokken. Op het scherm is één punt naar keuze volledig
uitgeschreven, met de controle met de hand ernaast. Het drielagenmodel is een deeltoets:
dwarskracht en pons, verankering en detaillering horen er niet bij.

**Scheurwijdte door belasting** (`solve_native_fem`, `crackWidth`, NEN-EN 1992-1-1
7.3.4). Per punt en per laag (onder x, onder y, boven x, boven y), onder de **frequente**
combinatie: de Nederlandse nationale bijlage toetst de scheurwijdte van gewapend beton
daaronder (bij 7.3.1(5), tabel 7.1N), niet onder de quasi-blijvende. De staalspanning
komt uit het drielagenmodel (de kracht in de buitenlaag gedeeld door de wapening, dus
met m_xy), de drukzone uit de lineair-elastische gescheurde doorsnede met α_e = E_s/E_cm.
Invoer: de toelaatbare scheurwijdte w_max (0,4 mm in X0 en XC1, 0,3 mm in XC2 tot en met
XC4, 0,2 mm in XD en XS) en de belastingsduur (k_t = 0,4 langdurend of 0,6 kortdurend);
k_1 = 0,8, k_2 = 0,5, f_ct,eff = f_ctm. Gerekend is alsof de doorsnede gescheurd is, ook
waar het moment onder het scheurmoment blijft: krimp kan de eerste scheur maken. Een laag
zonder trek wordt overgeslagen. De tabel geeft per punt de laag met de grootste
scheurwijdte.

**Momenten per zone** (op het scherm, en als tweede toets in de samenvatting): het
gemiddelde moment over de zones van NEN-EN 1992-1-1 bijlage I, met z = 0,9·d en zonder
m_xy. Dit was de toets van de vorige versie van het blad; de lengte van de bijleg volgt
eruit.

**Pons** (NEN-EN 1992-1-1 6.4), per soort paal: binnen, rand en hoek.

- V_Ed is de grootste paalreactie van die soort uit het lineaire model, en met de controle
  fysisch niet-lineair de grootste van beide. β = 1,15, 1,4 en 1,5 (figuur 6.21N). De last
  binnen de omtrek is niet afgetrokken.
- De omtrek u_1 ligt op 2d van de paalkop, of met een ponskop van de kop als cirkel met
  straal 0,56·b_k (6.4.2(9)), in de vloerdikte. Aan een rand en in een hoek loopt de
  omtrek haaks naar de vloerrand als dat korter is (6.4.2(4)); de paal staat a_r uit de
  rand.
- **ρ_l is een gemiddelde over een breedte** (6.4.4(1)): de aanwezige bovenwapening over
  het belaste vlak plus 3d aan weerszijden, tot de vloerrand. Het net boven ligt overal.
  De bijleg ligt over de kolomstrook (een half veld breed) en telt naar het deel van die
  breedte dat hij dekt, als hij voorbij de omtrek verankerd is. ρ_l = √(ρ_x·ρ_y), hooguit
  0,02; d is het gemiddelde van de twee lagen. Voor de randpaal geldt de kleinste van de
  rand langs x en de rand langs y.
- Bij de paalkop v_Ed tegen v_Rd,max (6.4.5(3)), met de dikte bij de paal.
- Met een ponskop die verder uitsteekt dan twee keer zijn verdikking ook de omtrek in de
  kop (6.4.2(11)). Met stroken zonder ponskop rekent de toets in de vloerdikte: veilig.
- Is v_Ed groter dan v_Rd,c, dan is ponswapening nodig. Met de keuze deuvelrails toetst
  het blad die: A_sw per omtrek (6.52) tegen het aantal rails maal de deuvel, het aantal
  omtrekken tot 1,5·d binnen u_out (6.54), de afstand tussen de rails op u_1 (hooguit
  1,5·d, 9.4.3) en v_Ed ≤ 1,5·v_Rd,c (6.4.5(1)). De grootste van die vier is de UC.

**Verder:** de bijleg boven (zo lang als de kolomstrook meer vraagt dan het net boven,
plus d en de verankeringslengte, en minstens c/2 + 2d + l_bd aan elke kant van de paal,
zodat hij voor de pons meetelt), de complete wapening rond een binnenpaal in 3D, de
paalreacties (ook te gebruiken in een ander blad: `#1.R_binnen`, `R_rand`, `R_hoek`, `R_paal`), het piekmoment boven de
binnenpaal begrensd op een vijfde van de paalreactie (m ≤ R/5 per meter) en getoetst met het
net boven en de bijleg, en krimp:
de vrije krimp volgens NEN-EN 1992-1-1 bijlage B en ACI 209R-92 en de verkorting over de
vloer. Standaard krimpt de vloer vrij: een vloer op palen ligt op grond die te slap is om op
te funderen, de palen buigen mee en houden de vloer niet vast, dus er ontstaat geen trek en
geen krimpscheur. Met de keuze *verhinderd* (een vloer die aan wanden, poeren of een
bestaande vloer vastzit) komen de minimumwapening (7.1) en een geschatte scheurwijdte met de
verhinderingsgraad (NEN-EN 1992-3 bijlage M) erbij.

**Zonder FEM Studio:** de blokken staan als NIET GEREKEND en het blad meldt dat de
krachtsverdeling, de wapening, de scheurwijdte en de paalreacties nog niet gerekend zijn,
met het eindoordeel "niet getoetst". Er is geen terugval op een andere rekenkern. Het
drielagenmodel rekent pas als het FEM-model er is, de scheurwijdte pas als het
drielagenmodel er is.

**Op papier** drie tot vier pagina's (de standaardinvoer drieënhalf, met de controle fysisch
niet-lineair, ponskop en stroken vier): de invoer, het rekenmodel in het kort, de twee
kleurvlakken, de tabel per punt, de tabel met de scheurwijdte, de bijleg, de paalreacties,
de controle fysisch niet-lineair met de wapening per zone in vijf groepen, de pons per
soort paal, de krimp en de samenvatting. Het model van het `@fem`-blok, het 3D-beeld, de
uitersten per combinatie, het uitgeschreven punt, de lineaire zones, alle niet-lineaire
zones en de toelichtingen staan alleen op het scherm.

## Nagerekend

Standaardinvoer (4 × 4 velden van 3,6 m, h = 250 mm, C30/37, q = 20 kN/m², netten
Ø12-150 onder en Ø10-150 boven, bijleg Ø12-150), met de antwoorden van Open FEM Studio
2026.44.2:

| Punt | m_x, m_y, m_xy [kNm/m] | A_s nodig / aanwezig [mm²/m] | UC staal | laag | σ_s [N/mm²] | w_k [mm] | UC |
|---|---|---|---|---|---|---|---|
| 1 binnenveld midden | 17,7 · 17,7 · 0,1 | onder 242 / 754 | 0,32 | onder y | 88 | 0,082 | 0,27 |
| 2 binnenveld paallijn | 24,8 · −11,2 · 0 | onder x 340 / 754, boven y 154 / 524 | 0,45 | onder x | 124 | 0,108 | 0,36 |
| 3 binnenpaal naast kop | −67,7 · −78,9 · 0 | boven 927 en 1080 / 1278 | 0,84 | boven y | 232 | 0,193 | 0,64 |
| 4 randveld midden | 38,0 · 17,3 · −0,2 | onder 522 en 389 / 754 | 0,69 | onder x | 190 | 0,167 | 0,56 |
| 5 randveld paallijn | 46,7 · −4,1 · 0 | onder x 639 / 754 | 0,85 | onder x | 233 | 0,204 | 0,68 |
| 6 randstrook vrije rand | 50,4 · 3,6 · 3,6 | onder x 738 / 754 | 0,98 | onder x | 268 | 0,234 | 0,78 |
| 7 hoekveld midden | 36,6 · 36,6 · −2,4 | onder 534 / 754 | 0,71 | onder y | 195 | 0,183 | 0,61 |
| 8 hoekveld diagonaal | −18,5 · −18,5 · 12,8 | boven 428 / 1278, onder 53 / 754 | 0,33 | boven y | 92 | 0,065 | 0,22 |
| 9 randpaal naast kop | −1,9 · −48,6 · 0 | boven y 665 / 1278 | 0,52 | boven y | 143 | 0,101 | 0,34 |

Het beton in de buitenlagen komt hoogstens op 0,33. Maatgevend is punt 6, de randstrook
langs de vrije rand in het hoekveld: de zones van de vorige versie gaven daar 0,77.

- **Het drielagenmodel met de hand, zuiver m_x** (punt 2: m_y drukt onder, m_xy = 0):
  z = 250 − 42 − 40 = 168 mm, A_s = m/(z·f_yd) = 24,84·10⁶/(168 · 434,8) = 340,1 mm²/m;
  FEM Studio geeft 340,1. De oude aanpak z = 0,9·d met d = 202 mm (z = 181,8 mm) geeft
  314,3 mm²/m: het drielagenmodel vraagt 8,2 % meer, omdat de arm tussen de twee netten
  kleiner is dan 0,9·d.
- **De scheurwijdte met de hand** (punt 6, onder x, Ø12-150, c = 30 mm, d = 214 mm):
  σ_s = 268,0 N/mm², x = 39,98 mm, h_c,ef = min(2,5·36; (250 − 39,98)/3; 125) = 70,0 mm,
  ρ_p,eff = 754/(1000 · 70,0) = 0,01077, α_e = 200 000/32 837 = 6,09;
  ε_sm − ε_cm = max((268,0 − 0,4 · 2,896/0,01077 · (1 + 6,09 · 0,01077))/200 000;
  0,6 · 268,0/200 000) = max(0,767; 0,804) ‰ = 0,804 ‰; s_r,max = 3,4 · 30 +
  0,8 · 0,5 · 0,425 · 12/0,01077 = 291,4 mm (onder de bovengrens van de nationale bijlage,
  (50 − 0,8 · 30) · 12 = 312 mm); w_k = 291,4 · 0,804·10⁻³ = 0,234 mm, tegen 0,30 mm
  UC = 0,78. FEM Studio geeft 0,2343 mm.
- **Wat m_xy doet in het hoekveld.** In het midden van het hoekveld (punt 7) weinig:
  534 mm²/m met m_xy, 501 zonder (+7 %). Op de diagonaal bij de eerste binnenpaal
  (punt 8) veel: bij volle belasting boven 428 mm²/m per richting, tegen 253 zonder m_xy
  (+69 %); bij schaakbord 2 (m = −13,6, m_xy = 17,5 kNm/m) boven 426 tegen 187 (+128 %),
  en onder 53 mm²/m waar zonder m_xy niets nodig was. In de randstrook (punt 6, het
  maatgevende punt) 738 tegen 690 mm²/m (+7 %).
- **Het blad rekent het zelf na.** Op het scherm staat voor het uitgeschreven punt de
  wapening volgens bijlage F met de hand en de scheurwijdte volgens (7.8) tot en met
  (7.11) met de hand, gedeeld door de uitkomst van FEM Studio (`ctl_3`, `ctl_w`): 1,000
  in alle varianten en in de punten 2, 3 en 8 van de standaardinvoer.
- Evenwicht: per belastinggeval Σ R = Σ last (in het `@fem`-blok; op papier voor de
  afwerking).
- Statica van het binnenveld: veldmoment min het gemiddelde steunmoment, over de hele
  vloerbreedte, gedeeld door w·l_n²/8 met de doorsneden één maas buiten de paalkop of
  verdikking: 0,99 (vlak), 0,98 (ponskop), 1,00 (stroken); over één veldbreedte
  1,00 tot 1,04.
- Het vorige rekenmodel van deze module (eigen plaatkern, 8 elementen per veld), met de
  buitenste paalrij op de rand en dezelfde definities: veld 26,3 → 27,8, kolomstrook
  44,4 → 57,0, piek 60,8 → 88,9 kNm/m, paalreactie 570 → 562 kN.

De minimumwapening bij krimp (7.1) voldoet met de standaardinvoer en de keuze *verhinderd*
niet (UC 2,02); dat was al zo.

Met de standaardinvoer is de pons maatgevend: binnenpaal V_Ed = 568 kN, v_Ed = 0,81 tegen
v_Rd,c = 0,63 N/mm², UC = 1,29. Het blad meldt dat ponswapening nodig is.

### Neutraal voorbeeld: raster 4 × 4 m (variant `raster-4x4`)

Vier keer vier velden van 4,0 m, a_r = 0,3 m, h = 250 mm, C30/37, q = 10 kN/m², afwerking
0,5 kN/m², netten Ø12-150 onder en Ø10-150 boven, bijleg Ø12-150, paalkop Ø400, CC2, met de
controle fysisch niet-lineair en deuvelrails (16 rails Ø12, 3 omtrekken). Gerekend met
Open FEM Studio 2026.46.3.

- **Evenwicht.** De vloer is 16,6 × 16,6 m = 275,56 m². Eigen gewicht 25 · 0,25 · 275,56 =
  1722,25 kN; FEM Studio geeft Σ last = Σ R = 1722,25 kN. UGT vol met de hand:
  1,35 · (1722,25 + 0,5 · 275,56) + 1,5 · 10 · 275,56 = 6644,4 kN; de niet-lineaire
  berekening geeft Σ R = 6644,44 kN.
- **Paalreacties.** Per veld q_d · L² = 24,11 · 16 = 385,8 kN. Lineair: binnen 439,5,
  rand 211,3, hoek 103,0 kN; de eerste binnenpaal krijgt 1,14 keer een veld. Niet-lineair
  is de grootste 450,3 kN (1,17 keer); het midden van de vloer 381,2 kN.
- **Pons, binnenpaal, met de hand.** d = (214 + 202)/2 = 208 mm; u_1 = 2π · (200 + 416) =
  3870 mm; v_Ed = 1,15 · 450 340/(3870 · 208) = 0,643 N/mm². ρ_l over 400 + 6 · 208 =
  1648 mm: de kolomstrook is 2000 mm breed, dus net en bijleg over de hele breedte,
  a_s = 524 + 754 = 1278 mm²/m; ρ_x = 1,278/214 = 0,00597, ρ_y = 1,278/202 = 0,00633,
  ρ_l = 0,00614. k = 1 + √(200/208) = 1,981; v_Rd,c = 0,12 · 1,981 · (100 · 0,00614 ·
  30)^(1/3) = 0,628 N/mm². UC = 1,02: ponswapening nodig. Het blad geeft 1,0246.
- **Ponswapening met de hand.** f_ywd,ef = 250 + 0,25 · 208 = 302 N/mm², s_r = 156 mm;
  A_sw = (0,643 − 0,75 · 0,628) · 3870 · 156/(1,5 · 302) = 230 mm² per omtrek, tegen
  16 · 113 = 1810 mm². u_out = 0,643/0,628 · 3870 = 3966 mm, op 431 mm van de paalkop:
  twee omtrekken. Rails: 3870/(1,5 · 208) = 12,4, dus 13. Het blad geeft 230 mm², 2 en 13;
  de UC met ponswapening is 13/16 = 0,81.
- **Rand- en hoekpaal.** u_1 = π · 616 + 2 · 300 = 2535 mm en π · 616/2 + 2 · 300 =
  1568 mm; UC = 0,90 en 0,75.
- **Wapening per zone, niet-lineair.** Veld 13,3 en 17,5 kNm/m (UC 0,22 en 0,29),
  randveld 32,4 (0,54), hoekveld 32,3 (0,54), boven de binnenpaal 26,5 in de kolomstrook
  (0,26) en 13,5 in de middenstrook (0,32). Met de hand voor het randveld: A_s =
  32,4·10⁶/(0,9 · 202 · 434,8) = 410 mm²/m tegen 754. De lineaire zones geven 0,58 onder
  en 0,43 boven.
- Overige toetsen: drielagenmodel 0,74, scheurwijdte 0,60, draagvermogen niet-lineair
  0,71 (benutting 0,614 maal γ_s), staalspanning karakteristiek 0,65. Maatgevend 0,81.

## Testgegevens

`test/varianten.json` beschrijft de varianten met hun verwachte uitkomsten: vlak,
ponskop, stroken, alles, rechthoekig en de vergelijking met het vorige model; de
standaardinvoer met punt 2, 3 en 8 uitgeschreven (de controle met de hand); `fnl`,
`fnl-ponskop` en `fnl-alles` met de controle fysisch niet-lineair; `krimp-verhinderd`; en
`raster-4x4`, het neutrale voorbeeld hierboven. Elke variant legt ook de pons vast.
`test/<naam>.json.gz` zijn de antwoorden van Open FEM Studio: per variant vier
belastinggevallen van het `@fem`-blok, de reeks van het drielagenmodel (54 of 60
aanroepen), de reeks van de scheurwijdte en, met de controle fysisch niet-lineair, het
antwoord van `compute_plate_analysis`. `node scripts/controleer.mjs --app <pad>`
rekent ze zonder FEM Studio na; `node scripts/fem-antwoorden.mjs --app <pad>` maakt ze
opnieuw.

## Buiten het blad

Puntlasten (wielen, stellingpoten), lijnlasten, vermoeiing, temperatuur, dwarskracht
buiten de pons, de detaillering (9.3 en 9.4: minimum- en maximumwapening, staafafstanden,
randwapening, de onderwapening over de paal), de paal en zijn draagvermogen, de voegen en
krachten in het vlak van de vloer (de scheurwijdte door krimp staat apart, niet opgeteld
bij die door belasting). De wapening per punt rekent op de lineaire krachtsverdeling.

**Status: controleren.** Nagerekend met de hand op de punten hierboven en op het neutrale
voorbeeld; nog niet op een referentieberekening van een hele vloer.
