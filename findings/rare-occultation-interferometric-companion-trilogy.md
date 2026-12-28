---
id: rare-occultation-interferometric-companion-trilogy
name: "Three rare stellar systems: a 1,957-day dust occultation due again in early 2027, the companion of 18 Peg, and a mid-eclipse infrared brightening"
batch_count: 3
short_description: "A star due to go dark for a year in 2027, a hidden companion seen at last, and an eclipse that glowed in infrared"
subtitle: "Next blackout: half-light 19 Feb 2027 if periodic, watch Jan-May 2027 · 18 Peg B = 1.72 Msun dwarf · W2 +23.7% during a 2018 eclipse"
claim: "Archival data identify three candidate rare systems: (A) Gaia DR4 6088716819028539008, an M2.5-M3 dwarf dimmed by dust to 3.67 +/- 0.11% of its optical flux for about 356 d every 1,956.8 d, with the sixth ingress predicted for 2027 February 19 if strictly periodic (95% range February 12 to April 22); (B) the companion of the B3 giant 18 Peg, resolved in archival VLTI/PIONIER data and weighed with Gaia DR4 at 1.72 +/- 0.05 (stat) +/- 0.04 (sys) solar masses, a luminous A/F dwarf and not a lone neutron star; and (C) a +23.7% (13.7 sigma) 4.6 um brightening of the known young dipper Gaia DR4 2082534881979041280 during its 2018 optical eclipse."
claim_type: new discovery
status: candidate
kind: rare-stellar-systems
uat:
  - Occultation
  - Circumstellar dust
  - Astrometric binary stars
  - Long baseline interferometry
moving: false
discoverer: "Brian Jordan (@bcjordan)"
discovered_date: "2026-12-23"
viewer: data-plot
images:
  figure: "findings/assets/rare-occultation-interferometric-companion-trilogy/hero_rare_systems_trilogy.webp"
  figure_caption: "Top: labelled geometry renders (A, C) and an 18 Peg sky-plane reconstruction (B). Bottom: real measurements"
  crosshair: false
  scale_label: "Renders not to scale; 18 Peg positions to scale"
coords: null
identifiers:
  - "Gaia DR4 6088716819028539008"
  - "VHS J132435.56-425103.4"
  - "18 Peg"
  - "HD 209008"
  - "HIP 108612"
  - "Gaia DR4 2721401749600227200"
  - "Gaia DR4 2082534881979041280"
  - "ASASSN-V J201504.29+462719.9"
  - "ZTF18aboksfn"
summary_rows:
  - label: A. When to watch
    value: "19 Feb 2027 if periodic; watch mid-Jan to mid-May"
    dim: "16-25 Mar if the last delay repeats; 21 Apr from optical data alone"
  - label: A. Position
    value: "201.148140, -42.851009 (J2017.5)"
    dim: "G = 19.25, i = 18.35; falls 3.59 mag to i near 21.9; galaxy 4.4 arcsec north"
  - label: A. Period
    value: "1,956.80 d (68% range 1,956.5-1,970.2 d)"
    dim: "eclipse 5 ran 25.5 +/- 4.5 d later than eclipse 4"
  - label: B. 18 Peg companion
    value: "1.72 +/- 0.05 +/- 0.04 solar masses"
    dim: "330.033100, +6.717450 (J2017.5) · 2,190 +/- 3 d orbit · 2.76 +/- 0.11% of the primary's H-band light"
  - label: C. Infrared brightening
    value: "4.6 um +23.7% (13.7 sigma), 3.4 um -8.1% (-5.2 sigma)"
    dim: "303.767915, +46.455527 (J2017.5) · 2018 May 18-20, G 2.76 mag fainter at the time"
credit:
  observed_by: "ESO (VST/OmegaCAM, MPG 2.2 m/WFI, VLT/VIMOS, VISTA; VLTI/PIONIER programs 093.C-0503, 109.23HT, 114.27FM); CTIO Mosaic; SkyMapper; ESA Gaia DR4; NASA WISE/NEOWISE; ZTF"
  prior_work: "18 Peg binary orbit: Irrgang et al. (2016); PIONIER observations and earlier detection limits: Frost et al. (2025). System C dipper and 2018 eclipse: Tzanidakis et al. (2025)"
  analyzed_by: "Brian Jordan (@bcjordan)"
data:
  survey: "ESO, NOIRLab, Gaia DR4, IRSA WISE/NEOWISE, ZTF and Optical Interferometry Database archives"
  release: "Public archival data, 1999-2026"
  usage_rules: "All inputs are public archive products."
known_check:
  date: "2026-12-24"
  sources:
    - "arXiv and web literature searches by name and identifier"
    - "AAVSO VSX, GCVS, ASAS-SN, ATLAS, Gaia DR3 variability, OGLE and TESS eclipsing-binary tables via VizieR (system A, 2026-12-23)"
    - "Existing Skydex findings"
  result: "No earlier report found of the system A eclipses, of a resolved 18 Peg companion, or of the system C infrared brightening. Not completed: SIMBAD and live VizieR (offline on 2026-12-24), the live VSX site (blocked automated access), and OpenAlex, NED and ADS (no usable query). Priority is therefore provisional."
reported_to: "not yet"
reproduce:
  command: "python3 findings/code/rare-occultation-interferometric-companion-trilogy/verify.py"
  files:
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/verify.py
      label: Recomputes fit quality, eclipse dates, predictions and infrared significances
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/catalog.csv
      label: Coordinates, identifiers, ephemerides and key measurements of the three systems
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/cena_photometry.csv
      label: "System A: 324 brightness measurements, including 14 flagged exclusions"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/cena_fits.csv
      label: "System A: best periodic fit and 300 bootstrap fits"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/cena_timing_fit.json
      label: "System A: fit with a separate time shift per eclipse"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/peg18_pionier.csv
      label: "System B: calibrated closure phases and squared visibilities"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/peg18_positions.csv
      label: "System B: measured and predicted companion positions"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/peg18_gaia_transits.csv
      label: "System B: Gaia DR4 along-scan positions per transit"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/peg18_bestfit.json
      label: "System B: best-fit joint orbit"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/w2_difference_photometry.csv
      label: "System C: two-star difference photometry for 11 same-season visits"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/w2_field_controls.csv
      label: "System C: 18 field stars measured the same way"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/w2_exposures.csv
      label: "System C: 26 single exposures of the 2018 May visit"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/w2_neowise_visits.csv
      label: "System C: infrared visit medians, 2014-2024"
    - path: findings/code/rare-occultation-interferometric-companion-trilogy/w2_optical_eclipse.csv
      label: "System C: Gaia and ZTF photometry around the 2018 eclipse"
  repo: null
  data_inputs: "Public ESO, NOIRLab, Gaia, IRSA, ZTF and Optical Interferometry Database archives"
viewer_data:
  # graph drawn from findings/code/rare-occultation-interferometric-companion-trilogy/cena_photometry.csv
  plot:
    mode: "phase"
    x_label: "Phase of the 1,956.8-day cycle"
    y_label: "Relative flux"
    series:
    - label: "VST"
      color: "#1d4ed8"
      style: "points"
      points: [[-0.49728518, 0.99573, 0.0154], [-0.49727832, 0.980248, 0.0247], [-0.48608772, 0.997001, 0.0148], [-0.48608082, 1.02451, 0.0229], [-0.48252055, 1.00511, 0.0156], [-0.44423203, 1.02001, 0.0148], [-0.43612484, 1.00419, 0.0133], [-0.42938459, 1.01101, 0.0133], [-0.42739446, 1.03178, 0.0132], [-0.42184184, 1.01259, 0.0134], [-0.40907405, 1.01954, 0.0131], [-0.40382972, 1.00983, 0.0133], [-0.38884962, 0.998738, 0.0146], [-0.38884267, 1.00002, 0.0131], [-0.38423641, 0.998791, 0.0166], [-0.38422832, 1.00957, 0.0134], [-0.37633593, 1.00026, 0.0154], [-0.37201217, 1.0085, 0.0148], [-0.37200667, 1.01063, 0.0131], [-0.37103341, 1.00403, 0.0186], [-0.37102659, 1.00168, 0.0133], [-0.36257049, 0.994381, 0.0137], [-0.36204086, 0.991346, 0.0169], [-0.35880727, 0.998742, 0.016], [-0.35880032, 1.00412, 0.0133], [-0.35466033, 0.997548, 0.0189], [-0.3546535, 0.993585, 0.0135], [-0.33450703, 1.00386, 0.0137], [-0.33423107, 0.984438, 0.014], [-0.33422403, 1.00995, 0.0208], [-0.33324632, 1.02017, 0.0177], [-0.32357018, 0.97069, 0.022], [-0.32356333, 0.965633, 0.014], [-0.31584876, 1.00456, 0.0156], [-0.31584191, 1.08629, 0.0269], [-0.30824179, 0.978656, 0.0179], [-0.30822937, 0.98017, 0.0132], [-0.30260214, 1.01141, 0.0159], [-0.3026005, 0.982132, 0.025], [-0.26894015, 1.01321, 0.0132], [-0.26842903, 1.01417, 0.0166], [-0.25519779, 1.01003, 0.0145], [-0.25467894, 1.00395, 0.0143], [-0.24090814, 0.999113, 0.0137], [-0.22560805, 1.01625, 0.0134], [-0.20967164, 1.03325, 0.0154], [-0.19848279, 1.00832, 0.013], [-0.19744696, 1.01113, 0.013], [-0.19590518, 0.996798, 0.014], [-0.19336295, 1.00158, 0.0139], [-0.18113409, 1.00324, 0.0135], [-0.18010556, 1.01236, 0.0187], [-0.17980591, 0.975424, 0.0297], [-0.17979567, 0.952285, 0.0306], [-0.17552412, 1.02188, 0.0137], [-0.17529722, 1.01698, 0.0145], [-0.16550441, 0.939146, 0.0253], [-0.15586476, 0.999158, 0.0138], [-0.15536307, 1.02921, 0.015], [-0.15532614, 1.00123, 0.0135], [-0.14562595, 1.00184, 0.0137], [-0.14561571, 1.01691, 0.0145], [-0.14516055, 1.00175, 0.0139], [-0.14512417, 1.02836, 0.0144], [-0.073744898, 1.0139, 0.0138], [-0.047199016, 0.99636, 0.0125], [-0.045615691, 0.990686, 0.0125], [-0.045204939, 0.98911, 0.0126], [-0.044699459, 0.987687, 0.013], [0.016637562, 0.032764, 0.00426], [0.017117519, 0.036771, 0.00406], [0.017635856, 0.040068, 0.00536], [0.069496839, 0.032843, 0.00365], [0.070498643, 0.040099, 0.00354], [0.070925237, 0.037712, 0.00381], [0.07247354, 0.03751, 0.00492], [0.076131275, 0.035528, 0.00344], [0.092381697, 0.037738, 0.0034], [0.1011546, 0.040246, 0.00527], [0.10466506, 0.034487, 0.0033], [0.10821339, 0.035438, 0.00341], [0.11796297, 0.041153, 0.00679], [0.11997381, 0.03897, 0.00458], [0.20161651, 0.803852, 0.011], [0.23706095, 0.892728, 0.0188], [0.23706771, 0.912192, 0.0128], [0.24653332, 0.912919, 0.0134], [0.25927431, 0.949215, 0.0129], [0.26569531, 0.952194, 0.0148], [0.26570209, 0.958939, 0.0128], [0.26974318, 0.929957, 0.0212], [0.26974995, 0.947865, 0.0134], [0.27765873, 0.98243, 0.0161], [0.27940258, 0.953239, 0.0147], [0.27940938, 0.9892, 0.0229], [0.2810172, 0.945218, 0.0241], [0.28104188, 0.959236, 0.0158], [0.28256885, 0.940854, 0.0241], [0.28257565, 0.976021, 0.0145], [0.2886778, 0.959157, 0.0154], [0.28868461, 0.989007, 0.0303], [0.29732071, 0.956751, 0.0197], [0.29732748, 0.965456, 0.0135], [0.30035565, 0.964859, 0.0159], [0.30036242, 0.973389, 0.0131], [0.30342168, 0.973899, 0.018], [0.30342855, 0.918595, 0.0346], [0.32027228, 0.94519, 0.0158], [0.32027919, 1.43787, 0.201], [0.32944462, 0.951659, 0.022], [0.32945139, 0.97562, 0.0141], [0.33248403, 0.946119, 0.0177], [0.33248935, 0.9723, 0.019], [0.33249364, 0.918738, 0.026], [0.36521015, 1.0008, 0.0129], [0.38102421, 1.03326, 0.0143], [0.38245005, 1.0061, 0.0147], [0.38456178, 1.00706, 0.0132], [0.39070856, 1.0047, 0.0139], [0.39217436, 1.00574, 0.0134], [0.39217945, 0.993623, 0.0147], [0.410081, 1.01377, 0.013], [0.41056554, 1.01312, 0.0133], [0.41320604, 1.00286, 0.0139], [0.41372379, 1.00878, 0.0144], [0.42798826, 1.01704, 0.018], [0.42847246, 1.01863, 0.0158], [0.4399797, 1.01104, 0.0146], [0.43998652, 1.0108, 0.0221], [0.44960324, 0.985526, 0.0263], [0.44961133, 0.985739, 0.0144], [0.45222903, 0.999944, 0.0194], [0.45223585, 0.989526, 0.014], [0.45653664, 1.02337, 0.0189], [0.46748382, 1.00378, 0.0156], [0.46749065, 1.00428, 0.013], [0.47103545, 1.01038, 0.0135], [0.47415366, 1.00365, 0.0156], [0.4741605, 1.0345, 0.0251], [0.47821274, 0.989752, 0.0173], [0.47821955, 0.989665, 0.0133], [0.48176846, 1.00695, 0.0158], [0.48177529, 0.981229, 0.0129], [0.48540214, 0.993187, 0.0147], [0.48541372, 0.966096, 0.0237], [0.49552098, 1.01917, 0.0188], [0.49552977, 0.995733, 0.0132], [0.49554658, 1.01105, 0.0139], [0.49809246, 1.02425, 0.0132], [0.49910082, 1.01609, 0.0135], [0.49911556, 1.01212, 0.0145], [0.49912241, 1.02036, 0.0195]]
    - label: "Gaia"
      color: "#c83232"
      style: "points"
      points: [[-0.44176497, 0.981148, 0.017], [-0.44172716, 0.984068, 0.017], [-0.44163714, 0.983807, 0.017], [-0.42971743, 1.00074, 0.017], [-0.42962742, 1.01797, 0.017], [-0.41002284, 1.04184, 0.017], [-0.34742793, 0.999141, 0.017], [-0.33734769, 0.992884, 0.017], [-0.33730988, 0.997626, 0.017], [-0.33595189, 1.01351, 0.017], [-0.33591405, 0.993813, 0.017], [-0.27280288, 1.01001, 0.017], [-0.26079539, 0.962774, 0.017], [-0.24627293, 0.998438, 0.017], [-0.24623511, 0.983887, 0.017], [-0.18277678, 0.977746, 0.017], [-0.16847153, 1.00126, 0.017], [-0.16843372, 1.02774, 0.017], [-0.15455089, 1.01088, 0.017], [-0.15451305, 1.00048, 0.017], [-0.081011959, 1.00221, 0.017], [-0.066873161, 0.999519, 0.017], [-0.066835337, 1.00538, 0.017], [-0.054315169, 0.9753, 0.017], [-0.054225139, 1.00218, 0.017], [0.21989609, 0.866409, 0.017], [0.22905752, 0.86885, 0.017], [0.27766115, 0.947329, 0.017], [0.27769897, 0.958235, 0.017], [0.28507349, 0.957133, 0.017], [0.28511133, 0.953037, 0.017], [0.30285617, 0.988742, 0.017], [0.3029462, 0.956899, 0.017], [0.32274033, 0.974368, 0.017], [0.32277815, 1.01786, 0.017], [0.32286818, 0.9781, 0.017], [0.322906, 0.974702, 0.017], [0.3281473, 0.960014, 0.017], [0.32823733, 0.925157, 0.017], [0.32827514, 1.00163, 0.017], [0.32836519, 1.00134, 0.017], [0.328403, 0.979205, 0.017], [0.32849303, 0.981561, 0.017], [0.36657151, 1.00645, 0.017], [0.36660932, 0.950304, 0.017], [0.36669934, 0.998413, 0.017], [0.37517217, 0.986673, 0.017], [0.37526219, 1.06577, 0.017], [0.39428776, 1.01646, 0.017], [0.41407225, 0.97451, 0.017], [0.41411011, 1.05802, 0.017], [0.42033449, 1.01035, 0.017], [0.42037231, 1.01852, 0.017], [0.42046233, 1.00266, 0.017], [0.4689392, 1.00687, 0.017], [0.46897702, 0.995611, 0.017], [0.47877729, 0.991286, 0.017], [0.4788151, 1.01778, 0.017], [0.49490381, 0.978658, 0.017], [0.49499383, 1.00506, 0.017]]
    - label: "WFI"
      color: "#d97706"
      style: "points"
      points: [[-0.21711256, 1.12358, 0.0322], [-0.21708857, 1.03437, 0.0264], [-0.19311973, 0.971228, 0.0249], [-0.19275448, 1.01418, 0.0317], [-0.1926632, 0.981652, 0.0262], [-0.10617735, 0.991527, 0.0254], [-0.085726126, 0.988589, 0.0252], [-0.084799816, 0.980861, 0.0251], [-0.078055747, 1.00586, 0.0255], [-0.077558735, 1.01215, 0.0258], [-0.073585815, 0.990108, 0.0251], [-0.073552114, 1.0025, 0.0259], [-0.07251834, 1.00738, 0.0255], [-0.071995019, 0.999693, 0.0254], [-0.063320141, 1.00013, 0.0254], [-0.062577014, 1.00005, 0.0253], [-0.062284809, 1.0077, 0.0256], [-0.06176531, 0.998905, 0.0255], [-0.058219477, 1.00007, 0.0253], [-0.047463244, 0.996217, 0.0332], [-0.047459077, 0.965244, 0.0254], [-0.042812681, 0.980852, 0.0398], [-0.042413877, 0.968764, 0.0249], [-0.040266824, 0.934977, 0.0262], [-0.0091759604, 0.692956, 0.0195], [-0.0081940485, 0.498557, 0.0153], [0.35571194, 0.892226, 0.0484], [0.35576153, 1.13217, 0.0397], [0.35576745, 1.05075, 0.0289], [0.3561426, 0.979377, 0.0569], [0.35614731, 0.941208, 0.0308], [0.35615256, 0.987847, 0.0258], [0.38426366, 0.966329, 0.0266], [0.38430298, 0.981143, 0.0251], [0.38534281, 0.970494, 0.0305]]
    - label: "MOSAIC"
      color: "#047857"
      style: "points"
      points: [[0.0060402132, 0.033299, 0.00564], [0.0060425298, 0.039266, 0.00531], [0.0060541416, 0.053002, 0.00629], [0.0060564571, 0.030696, 0.00641], [0.006112867, 0.039038, 0.031], [0.0061157763, 0.011963, 0.0302], [0.0061306409, 0.024671, 0.00943]]
    - label: "SkyMapper"
      color: "#7c3aed"
      style: "points"
      points: [[0.17414491, 0.497508, 0.07], [0.17414491, 0.522396, 0.05], [0.21196172, 0.865366, 0.08], [0.21196172, 0.87579, 0.07]]
    - label: "VIMOS"
      color: "#111827"
      style: "points"
      points: [[0.094693809, 0.041408, 0.0151], [0.094697719, 0.037377, 0.0038]]
---

## Plain-language summary

A faint red star near the galaxy Centaurus A goes almost completely dark for about a year, every 5.4 years, and should start fading again between February and April 2027. We also report the hidden companion of the bright star 18 Pegasi, seen directly in archival data, and a young star that brightened in the infrared while dust blocked its visible light.

## Introduction

Long dusty eclipses, unseen companions and infrared echoes each probe material that is normally invisible around stars. All three signals here were already sitting in public archives.

## Methods

**A:** 310 optical and infrared measurements (1999–2026) were fitted with a periodic dust-extinction model, with dates from 300 block-bootstrap fits. **B:** 480 PIONIER closure phases and visibilities from eight nights were fitted jointly with 85 Gaia DR4 transits and 94 velocities. **C:** WISE images were differenced against ten same-season visits while fitting the neighbour 9.1″ away; 18 field stars supplied 180 control measurements.

## Results

| System | RA, Dec (J2017.5) | Key result |
|---|---|---|
| A. Gaia DR4 6088716819028539008 | 201.148140, −42.851009 | P = 1,956.80 d; half-light width 356 d; optical floor 3.67 ± 0.11% |
| B. 18 Peg (HD 209008) | 330.033100, +6.717450 | M₂ = 1.72 ± 0.05 ± 0.04 M☉; P = 2,190 ± 3 d; a = 16.33 ± 0.12 mas |
| C. Gaia DR4 2082534881979041280 | 303.767915, +46.455527 | 4.6 µm +23.7% (13.7σ); 3.4 µm −8.1% (−5.2σ) |

**A:** Half-light ingress is predicted for 2027 February 19 (95% range February 12 to April 22). Eclipse 5 ran 25.5 ± 4.5 d later than eclipse 4 (5.6σ), and a repeat gives March 16–25. **B:** The companion lowers PIONIER χ² from 826 to 172, and Gaia plus velocities alone predict all five measured positions (χ² ≤ 4.4 for two degrees of freedom). Its light matches an A/F dwarf and excludes a lone neutron star or white dwarf. **C:** No control reached the target's 4.6 µm change (maximum +3.6%).

## Discussion

**A:** Eclipses 2 and 3 are thinly sampled, and the occulter could be a warped disk, a dust stream or a clump. Spectra are needed before early February 2027, then weekly resolved imaging to mid-May; a galaxy 4.4″ north demands good seeing. **B:** Three epochs test the orbit but cannot locate the companion alone, and the velocities need instrument offsets or a slow drift. **C:** The 2018 eclipse was a series of dips from February to July, and the infrared visit sampled two days of it. The brightening lasted between 1.8 and 361 days, so "flash" is unproven; warm dust (490–930 K) and CO gas both fit. Panels A and C of the overview are illustrative renders, not images.

![System A: 27 years of photometry, real VST images, folded eclipses, and the January-May 2027 forecast](findings/assets/rare-occultation-interferometric-companion-trilogy/cena_1957d_blackout_forecast.webp)

![System B: PIONIER closure phases and visibilities, Gaia DR4 wobble, velocities, and the joint orbit of 18 Peg](findings/assets/rare-occultation-interferometric-companion-trilogy/peg18_pionier_gaia_detection.webp)

![System C: WISE difference images, the 2018 optical eclipse, single exposures, and 180 control measurements](findings/assets/rare-occultation-interferometric-companion-trilogy/mid_eclipse_w2_flash_anatomy.webp)
