Identifiers that start with `M_`, `O_`, `A_`, `H_`, `S_`, `K_`, `W_`, `Z_`
are AstrologConstants. `castro` checks most of them for validity.
The constants prefixed by `K_` and `Z_` are not checked;
they are passed through verbatim.

Almost all of the names are the same as the Astrolog names.
Some of the names in these tables are derived. In particular,<br>
`'-'`, `'.'`, `':'`, `' '` are replaced with `'_'`;<br>
`'('`, `')'`, `','` are removed.

The names must have the prefix, for example `S_Taurus`, `S_M_C_`.
There must be at least 3 characters after the prefix; typically that
is unambiguous; in a few cases more characters are required.
`castro` warns/errors if ambiguous and
uses the first one it finds; this is typically what is wanted since
the search is sorted.

Some groups, a group is distinguished by the prefix, have a low priority
section. If there is not a default match, then a low priority match
is used. For example, `H_Whole_EP` is the primary, and `H_W_EP` is the
low priority.

These tables are programatically assembled;
they are extracted from the `Astrolog` source, massaged, and output.

### Signs - prefix: `S_`
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Aries (1) | Taurus (2) | Gemini (3) | Cancer (4) | Leo (5) | Virgo (6) |
| Libra (7) | Scorpio (8) | Sagittarius (9) | Capricorn (10) | Aquarius (11) | Pisces (12) |

### Months - prefix: `M_`
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| January (1) | February (2) | March (3) | April (4) | May (5) | June (6) |
| July (7) | August (8) | September (9) | October (10) | November (11) | December (12) |

### Days - prefix: `W_`
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Sunday (0) | Monday (1) | Tuesday (2) | Wednesday (3) | Thursday (4) | Friday (5) |
| Saturday (1)  
### Aspects - prefix: `A_`
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Con (1) | Opp (2) | Squ (3) | Tri (4) | Sex (5) | Inc (6) |
| SSx (7) | SSq (8) | Ses (9) | Qui (10) | BQn (11) | SQn (12) |
| Sep (13) | Nov (14) | BNv (15) | BSp (16) | TSp (17) | QNv (18) |
| TDc (19) | Un1 (20) | Un2 (21) | Un3 (22) | Un4 (23) | Un5 (24) |
| Par (25) | CPr (26) 
#### Aspects - low priority match
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Conjunct (1) | Opposite (2) | Square (3) | Trine (4) | Sextile (5) | Inconjunct (6) |
| SemiSextile (7) | SemiSquare (8) | SesquiQuadrate (9) | Quintile (10) | BiQuintile (11) | SemiQuintile (12) |
| Septile (13) | Novile (14) | BiNovile (15) | BiSeptile (16) | TriSeptile (17) | QuatroNovile (18) |
| TreDecile (19) | Undecile (20) | BiUndecile (21) | TriUndecile (22) | QuatroUndecile (23) | QuintUndecile (24) |
| Parallel (25) | ContraParallel (26) | Quincunx | Octile 
### Houses - prefix: `H_`
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Placidus (0)| Koch (1)| Equal (2)| Campanus (3)| Meridian (4)| Regiomontanus (5)|
| Porphyry (6)| Morinus (7)| Topocentric (8)| Alcabitius (9)| Krusinski (10)| Equal_MC (11)|
| Pullen_S_Ratio (12)| Pullen_S_Delta (13)| Whole (14)| Vedic (15)| Sripati (16)| Horizon (17)|
| APC (18)| Carter_P_Equat_ (19)| Sunshine (20)| Savard_A (21)| Null (22)| Whole_MC (23) |
| Vedic_MC (24) | Equal_Balanced (25) | Whole_Balanced (26) | Vedic_Balanced (27) | Equal_EP (28) | Whole_EP (29) |
| Vedic_EP (30) | Equal_Vertex (31) | Whole_Vertex (32) | Vedic_Vertex (33) | Porphyry_EP (34) | Porphyry_Vertex (35) |
| Pullen_SR_EP (36) | Pullen_SR_Vertex (37) | Pullen_SD_EP (38) | Pullen_SD_Vertex (39) 
#### Houses - low priority match
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| E_Asc (0) | E_MC (1) | P_SR (2) | P_SD (3) | Ratio (4) | Delta (5) |
| S_Ratio (6) | S_Delta (7) | Albategnius (8) | Albategnus (9) | W_Asc (10) | V_Asc (11) |
| W_MC (12) | V_MC (13) | E_Bal (14) | W_Bal (15) | V_Bal (16) | E_EP (17) |
| W_EP (18) | V_EP (19) | E_Ver (20) | W_Ver (21) | V_Ver (22) | P_EP (23) |
| P_Ver (24) | SR_EP (25) | SR_Ver (26) | SD_EP (27) | SD_Ver (28) 
### Objects - prefix: `O_`
#### Planets
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Earth (0) | Sun (1) | Moon (2) | Mercury (3) | Venus (4) | Mars (5) |
| Jupiter (6) | Saturn (7) | Uranus (8) | Neptune (9) | Pluto (10)
#### Asteroids
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Chiron (11) | Ceres (12) | Pallas (13) | Juno (14) | Vesta (15)
#### Nodes
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| North_Node (16) | South_Node (17)
#### Others
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Lilith (18) | Fortune (19) | Vertex (20) | East_Point (21)
#### Cusps
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Ascendant (22) | 2nd_Cusp (23) | 3rd_Cusp (24) | Nadir (25) | 5th_Cusp (26) | 6th_Cusp (27) |
| Descendant (28) | 8th_Cusp (29) | 9th_Cusp (30) | Midheaven (31) | 11th_Cusp (32) | 12th_Cusp (33) |

#### Uranians
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Vulcan (34) | Cupido (35) | Hades (36) | Zeus (37) | Kronos (38) | Apollon (39) |
| Admetos (40) | Vulkanus (41) | Poseidon (42)
#### Dwarfs
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Hygiea (43) | Pholus (44) | Eris (45) | Haumea (46) | Makemake (47) | Gonggong (48) |
| Quaoar (49) | Sedna (50) | Orcus (51)
#### Moons
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Phobos (52) | Deimos (53) | Ganymede (54) | Callisto (55) | Io (56) | Europa (57) |
| Titan (58) | Rhea (59) | Iapetus (60) | Dione (61) | Tethys (62) | Enceladus (63) |
| Mimas (64) | Hyperion (65) | Titania (66) | Oberon (67) | Umbriel (68) | Ariel (69) |
| Miranda (70) | Triton (71) | Proteus (72) | Nereid (73) | Charon (74) | Hydra (75) |
| Nix (76) | Kerberos (77) | Styx (78) | JupCOB (79) | SatCOB (80) | UraCOB (81) |
| NepCOB (82) | PluCOB (83)
#### Stars
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Sirius | Canopus | Rigil_Kent_ | Arcturus | Vega | Capella |
| Rigel | Procyon | Betelgeuse | Achernar | Agena | Altair |
| Acrux | Aldebaran | Antares | Spica | Pollux | Fomalhaut |
| Deneb | Becrux | Regulus | Adara | Castor | Shaula |
| Bellatrix | Gacrux | Alnath | Alnilam | Miaplacidus | Alnair |
| Alioth | Dubhe | Wezen | Kaus_Austr_ | Alkaid | Sargas |
| Menkalinan | Peacock | Alhena | Avior | Murzim | Alphard |
| Polaris | Algol | Suhail | Alcyone | Andromeda | Zeta_Retic_ |
| Galactic_C_ | Great_Attr_ 
#### Extra
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| 1st_Cusp | 4th_Cusp | 7th_Cusp | 10th_Cusp 
#### Objects - low priority match
|     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- |
| Node | Nod_ | Rahu | Ketu | M_C_ | I_C_ |
| 1st | 4th | 7th | 10th | Vulcanus | Star |
| Orion | Pleiades | M31 | Milky_Way 
