# freebird.workspace.finrep-all

All FINREP templates that the ECB BIRD release of November 2026 (`REL_RD20260301_CT202610291646`, FINREP 4.3, SM Cubes 2.0) gives calculation rules for: 62 templates, as one release of independently hosted module repositories.

This repository is the release's entry point. It holds no artefacts itself: its manifest pins every module repository by version and commit.

## How it was made

BirdBench's FINREP workflow imported the release's metadata export, parsed its routines into mappings, header coordinates and join configuration, and ran the workflow's own steps for every template. SMCubes Studio then split the result into modules named and shaped like FreeBIRDHub's `freebird.report-release.corep_finrep` v0.9.22 (`freebird.<kind>.<scope>`, four modules per template). The calculation code is generated from this content: Python by the workflow's code generator, and Go from that Python.

## Reuse of freebird.report-release.corep_finrep v0.9.22

This release is aligned with `freebird.report-release.corep_finrep` v0.9.22 (commit `4c32c062a05c8747eb1485c3bd71957457b4d68e`).

- Every v0.9.22 shared module that FINREP needs is a dependency at v0.9.22's own version and commit, not republished: the shared definitions, the input layer, the shared derivations and mappings, and the FINREP configuration.
- What this import adds to those shared modules is in new `-extensions` modules of the same kinds (`freebird.reference-definition-extensions.finrep`, `freebird.semantic-integration-extensions.finrep`, `freebird.configuration-extensions.finrep`, `freebird.manual-derivation-extensions.finrep`), and input-layer additions in `freebird.input-extensions.finrep`. No published module is changed.
- All 62 templates are new modules of this release. 60 were first published as version 0.1.0.
- F 04.01 and F 05.01 (new in v0.1.4): up to v0.1.3 the release reused v0.9.22's own modules for these two templates. From v0.1.4 it carries this import's modules for them, made from the BIRD release's routines like the other 60 templates. v0.9.22 already publishes modules named `freebird.<kind>.f-04-01` and `freebird.<kind>.f-05-01`, so this release's are named `freebird.<kind>.f-04-01-ecb` and `freebird.<kind>.f-05-01-ecb` (four kinds each), in repositories of their own. v0.9.22's modules are unchanged. From v1.0.1 these eight modules carry the plain names: see "Changes in v1.0.1" below.
- In each later version, a module whose content changed, and a module that pins one, is re-published with that version's number (v0.1.1, v0.1.2, v0.1.3, v0.1.4, v0.1.5, v0.1.6, then v0.1.7: see "Changes in v0.1.7" below); every other module keeps the pin of the version that last published it.

## Import

Import `prototype_repo_manifest.json` with SMCubes Studio's GitHub workspace import (Prototype Module Repo Manifest), at tag `v1.3.0`.

## Generated derivations

The derived fields that the release's logical transformation rules define are generated as Python and published in `freebird.generated-python.derivations` (new in v0.1.3). The configuration turns on every one of them that runs as generated: 43 derived fields from v0.1.6 (34 in v0.1.5). From v0.1.6 the generated derivations also count the days between two dates (the past-due band, the time since initial recognition) and read rows reached through a table the rule does not name (the commercial real estate loan indicator, a credit facility's derived default status). Each reads its inputs from the input-layer tables the release's rule names, through the input model's links. Where a rule tests an accounting classification that no input-layer row holds (4 and 47), it reads the input-layer classifications that stand for it (40 and 43, 44 and 49). A derived field replaces the value the input data states for it. For the gross carrying amount of the instrument role, the shared manual derivation is the one used, as before.

The others stay off, each with its reason in the configuration's notes: 7 read tables their class has no link to in the input model, and `R_DER_SHRT_PSTN_ACCNTNG_CLSSFCTN` gives a short position the asset classifications 2 and 3, while FINREP's cells select the liability ones (23 and 33). In its place, `freebird.manual-derivation-extensions.finrep` carries a hand-written derivation (new in v0.1.6): a short position is held for trading (IFRS 9 BA.7 (b)), so it is 23 under IFRS and 33 under national GAAP. Setup Database merges the derivations that are on into the input model. A workspace import installs these files only in a BirdBench version from 15 December 2026 or later.

## Input-layer additions

| variable | added on | why | issue |
|---|---|---|---|
| `CLLTRLZD` Collateralized | Instrument | 116 FINREP routines in 17 templates filter on it; no input-layer cube had it | [freebird.input-layer.eil issue 1](https://github.com/BIRD-Software-Solutions/freebird.input-layer.eil/issues/1) |

## Not in this release

- **Layout only: the BIRD release gives no calculation rules for them** (no table cube, no routine, no transformation rule). 62 FINREP templates: F 00.01, F 01.03, F 02.00, F 03.00, F 06.01, F 11.03, F 11.03.1, F 11.04, F 12.00, F 12.01.a, F 12.01.b, F 13.02.1.a, F 13.02.1.b, F 13.02.1.c, F 13.03.1.c, F 16.01 to F 16.08, F 17.01 to F 17.03, F 18.01, F 20.03, F 20.07.1, F 21.00, F 22.01, F 22.02, F 23.01, F 23.03, F 23.05, F 23.06, F 24.01 to F 24.03, F 25.01.a to F 25.01.d, F 25.03.a, F 25.03.b, F 30.01, F 30.02, F 31.02, F 40.02, F 41.02, F 43.00, F 44.01 to F 44.04, F 45.01 to F 45.03, F 46.00, F 47.00.
- **Asset encumbrance** (not FINREP): its 17 tables with routines and 6 layout-only tables.
- **"Data points" companion tables**: those of a template in this release are inside that template's report-template module, F 05.01's included; those of layout-only templates stay out with them.

## Test cases

FINREP test cases for this workspace, each with an Excel input, a Gherkin feature and a traceability matrix, are in [freebird.testsuite.finrep-all](https://github.com/FreeBIRDHub/freebird.testsuite.finrep-all). The cases for v0.1.6 state input-layer values for the fields that are now derived; their expected values are worked out by hand from the release's rules.

## FreeBIRD's tests on F 04.01 and F 05.01

From v0.1.4, F 04.01 and F 05.01 compute from the BIRD release's own routines, as the other templates do. FreeBIRD's four tests for these templates were written for v0.9.22's hand-made modules, which classify instruments through their own products. The release's routines classify securities by four input fields instead: the security type, the position type (long or short), the held-for-sale indicator and the primary-issuer indicator.

- **With the FINREP-all suite's copies of FreeBIRD's inputs: 4 of 4 pass, in Python and in Go.** These copies fill those four fields, and are otherwise FreeBIRD's inputs.
- **With FreeBIRD's own inputs: 2 of 4 pass.** The two loan-and-guarantee tests pass. The two full-coverage tests fail, because their input leaves the four fields blank:

| full-coverage input | F 04.01 R0070 C0010 | F 05.01 R0060 C0005 |
|---|---|---|
| FreeBIRD's own | 0 | 316,386 |
| with the security type filled | 0 | 449,616 |
| with security type, position type, held for sale and primary issuer filled | 23,471 | not measured |
| the FINREP-all suite's copy | 23,471 | 449,616 |
| FreeBIRD's expected value | 23,471 | 449,616 |

F 05.01's difference (133,230) is the non-negotiable securities that R0060 selects by their security type. F 04.01's R0070 selects debt securities: the security type and position type say which positions are debt securities, and the cell asks for the primary issuer.

## Modules: 254 new, 8 reused

| module | version | repository | commit |
|---|---|---|---|
| `freebird.configuration-extensions.finrep` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.configuration-extensions.finrep | `99104002897c89077a9d043aa860993950130ff8` |
| `freebird.generated-python.derivations` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.generated-python.derivations | `01efb27f8f4ba2776d31f9c2b621ac56510ad18b` |
| `freebird.input-extensions.finrep` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.input-extensions.finrep | `ce9264094dbd33525a51aaa72051cbd0fee92712` |
| `freebird.manual-derivation-extensions.finrep` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.manual-derivation-extensions.finrep | `b2c6989555f5e7e05629c200fd6da7937a3fb905` |
| `freebird.reference-definition-extensions.finrep` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.finrep | `d54161d14a9075d4d4bd3f6b1a7913965bc7f19b` |
| `freebird.reference-output-layer.f-01-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-01-01 | `3e83b7b3a1e263534e74159d9052d1152794559a` |
| `freebird.reference-output-layer.f-01-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-01-02 | `34865591096f1fe110dc32840c880fe2848b4630` |
| `freebird.reference-output-layer.f-04-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-01-ecb | `c69f9b37fed2c048aaf630dfb3fffe34672df530` |
| `freebird.reference-output-layer.f-04-02-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-02-1 | `90649409c00a1a3b345062929ca9abaebcf2dbf9` |
| `freebird.reference-output-layer.f-04-02-2` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-02-2 | `3252584e22e623c331310d89fed8de2e132b8c4f` |
| `freebird.reference-output-layer.f-04-03-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-03-1 | `502fa80a87db25eb283fe8c40a9f011d1d7c510a` |
| `freebird.reference-output-layer.f-04-04-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-04-1 | `bc171cc080d5635b32e72cbb3145813f57cd743b` |
| `freebird.reference-output-layer.f-04-05` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-05 | `7c243398634a948dde227e64e2755fed1dc18fba` |
| `freebird.reference-output-layer.f-04-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-06 | `d12c9dada50975907e55092228f3b7220110b580` |
| `freebird.reference-output-layer.f-04-07` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-07 | `ea3cbc9ebfbac0f8608def448bedc5cca9f4fb83` |
| `freebird.reference-output-layer.f-04-08` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-08 | `11cdc95129c817f86cd6e1492df8015996f5c451` |
| `freebird.reference-output-layer.f-04-09` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-09 | `3e2cb3a3afe12d0c11374b99f0fec45f3ea3b08b` |
| `freebird.reference-output-layer.f-04-10` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-04-10 | `ba00c78aa0c99c49838c1ec36a9ad4db31b7dfa4` |
| `freebird.reference-output-layer.f-05-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-05-01-ecb | `9ad4478c2dadb9c639821284874493ca2c3d62f9` |
| `freebird.reference-output-layer.f-07-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-07-01 | `18e0e45fc37118b06bbd58000b6963f3234628be` |
| `freebird.reference-output-layer.f-07-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-07-02 | `8230be13e4170c8a9cbbaee68b15e722b55334e9` |
| `freebird.reference-output-layer.f-08-01-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-08-01-a | `3f17e6e49498b8fc173684e476cec30af9d6fd08` |
| `freebird.reference-output-layer.f-08-01-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-08-01-b | `e84b917fe291f81c051c8ed47eac72e43c689c6f` |
| `freebird.reference-output-layer.f-08-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-08-02 | `ab9f83b0702aeb3be21a483d698bfbdac58d44f5` |
| `freebird.reference-output-layer.f-09-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-09-01 | `67cf784d78e1e9f702f403bc712773ba943131c4` |
| `freebird.reference-output-layer.f-09-01-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-09-01-1 | `fdc8ee6c36ca22837c67dbacca936ec25053ed05` |
| `freebird.reference-output-layer.f-09-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-09-02 | `246c392391ceffe935dc81553832f61940e42870` |
| `freebird.reference-output-layer.f-10-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-10-00 | `3192ad7f66cbf98f9532ffb566ece49caf7d76f2` |
| `freebird.reference-output-layer.f-11-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-11-01 | `5d46125ff01cf87a2b4be68f8855d144f8365e14` |
| `freebird.reference-output-layer.f-11-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-11-02 | `dfc657a0f308b23f826d446f230b0c1861a86bcd` |
| `freebird.reference-output-layer.f-12-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-12-02 | `60c65ea05a86df8fea038a4e413d931c64f8f117` |
| `freebird.reference-output-layer.f-13-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-13-01 | `d490144842fa09f10b5ec1d24a221f2cf188c756` |
| `freebird.reference-output-layer.f-13-03-1-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-13-03-1-a | `cb0d2311e1ddee5135872b529288631329d1def7` |
| `freebird.reference-output-layer.f-13-03-1-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-13-03-1-b | `07e435cf77745f9e2cf9e9117faafdcda6df85d2` |
| `freebird.reference-output-layer.f-14-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-14-00 | `dc06c3b2c4f40b3a4645ad878f08414096538af9` |
| `freebird.reference-output-layer.f-15-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-15-00-a | `bc6b3fbcff228960ccc772a5d92fdf7b23c7de48` |
| `freebird.reference-output-layer.f-15-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-15-00-b | `bb18fddb42f295658024c8599546aae94def7c71` |
| `freebird.reference-output-layer.f-18-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-00-a | `57612859ced86ed6c581307068b813d2623ea8de` |
| `freebird.reference-output-layer.f-18-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-00-b | `89b16d0ca70dd63a518dba1ebb3d6ebca0b53359` |
| `freebird.reference-output-layer.f-18-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-00-c | `b7210773aaabcf80d1150d0bc521a1f2538c649b` |
| `freebird.reference-output-layer.f-18-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-00-d | `c17a8302aa45afdd7206da3f92c4e3910c8de388` |
| `freebird.reference-output-layer.f-18-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-00-e | `00f4625458e619e7d4c6ec353080b9f2dfa28646` |
| `freebird.reference-output-layer.f-18-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-02-a | `2d48db6a1fc1546d9e763f0d1e88b62fd93d3ca6` |
| `freebird.reference-output-layer.f-18-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-02-b | `d5fde058778559e9a565c8c0aec2e120271c0e85` |
| `freebird.reference-output-layer.f-18-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-18-02-c | `a57565c40160354e8c8f1c00c1a105ddbfe6f2cd` |
| `freebird.reference-output-layer.f-19-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-19-00-a | `746f10e8584e5740ed8e4592bb6324a0cb4943bc` |
| `freebird.reference-output-layer.f-19-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-19-00-b | `258759a986c764c501500f40b5aec069977090b1` |
| `freebird.reference-output-layer.f-19-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-19-00-c | `9386b18cf157694c4874e6cd2553bb79137cd295` |
| `freebird.reference-output-layer.f-19-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-19-00-d | `4019917f5168daa1a27d7488f6a771de7be824c3` |
| `freebird.reference-output-layer.f-19-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-19-00-e | `38b418eef0707b06164601672b312798a170b0df` |
| `freebird.reference-output-layer.f-20-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-20-01 | `3c598fdff8bbff158a5c5e5a12adc1e5695bd220` |
| `freebird.reference-output-layer.f-20-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-20-02 | `d714efdcff1dbd22b2c360b78eb57b0de8c3e2e4` |
| `freebird.reference-output-layer.f-20-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-20-04 | `5a3ea672a0f74864711bce7bcfb81ca7dbfaf71c` |
| `freebird.reference-output-layer.f-20-05-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-20-05-a | `5cf251a6a615533af6177c8fd5115fa669cec942` |
| `freebird.reference-output-layer.f-20-05-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-20-05-b | `b970d7fe48bfc97dfb2e97ab0c60f6cdf6b03744` |
| `freebird.reference-output-layer.f-20-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-20-06 | `63418ba4f20b694f0f915e23ca59fe239534e45c` |
| `freebird.reference-output-layer.f-23-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-23-02 | `f90e768abd231a8a53c56230f671abe80ac6c7e7` |
| `freebird.reference-output-layer.f-23-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-23-04 | `1da625fa1381b0a52feeed76563382d02747fe83` |
| `freebird.reference-output-layer.f-25-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-25-02-a | `a8f529b1d9bfb57a291e6fb4452cd3ac8222f632` |
| `freebird.reference-output-layer.f-25-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-25-02-b | `e226a08fb5d16ebe82de33b8269f186be3d454bf` |
| `freebird.reference-output-layer.f-25-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-25-02-c | `1145d753d6ce9afd848a605e0ebddf77a6ede562` |
| `freebird.reference-output-layer.f-26-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-26-00-a | `920a430c49b7c42ae805d866a2b0d86be39d8339` |
| `freebird.reference-output-layer.f-26-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-26-00-b | `a76f3ac3d1a4d94c216299beed660935dfa5f9fd` |
| `freebird.reference-output-layer.f-31-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-31-01 | `d2240682b9e0d6663db4084d83a7a834133eba1a` |
| `freebird.reference-output-layer.f-40-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-40-01 | `a72e107567ec9b4686dcced423e7bc95ec6ab32a` |
| `freebird.reference-output-layer.f-41-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-41-01 | `91277091ea82a9d937ca1df16343f17fe495d166` |
| `freebird.reference-output-layer.f-42-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-output-layer.f-42-00 | `feca060176cb614d1b2bc9ce260e31b6a4a9d634` |
| `freebird.report-template.f-01-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-01-01 | `8f269799a6aa810333e31419e5f6069e7911c0b5` |
| `freebird.report-template.f-01-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-01-02 | `8fb11aeb6d9c28caf0dee006b08cd80e0a9d22fc` |
| `freebird.report-template.f-04-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-01-ecb | `41259686c1a265bd9d6a63f65f2b4186fd4db8f8` |
| `freebird.report-template.f-04-02-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-02-1 | `da2f96ff65ac5ed2526481c091b821adf5a0e756` |
| `freebird.report-template.f-04-02-2` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-02-2 | `f0aa0ccbdb05aed238a9344be6494981baa065e7` |
| `freebird.report-template.f-04-03-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-03-1 | `5e3a34334083f85cc5c0c45906ea9ca93798c83a` |
| `freebird.report-template.f-04-04-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-04-1 | `dfd04fb8b26c4a81b40d98f566d4c0ec141c01c9` |
| `freebird.report-template.f-04-05` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-05 | `91361c6193c5c0de855bc36e827e1b15f1b2a538` |
| `freebird.report-template.f-04-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-06 | `8258b2677eb12fba189652a946aae9a5356e18ec` |
| `freebird.report-template.f-04-07` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-07 | `3e3ca1e8313975022e56bdfb249bbff88aa49c29` |
| `freebird.report-template.f-04-08` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-08 | `ea4f1e06294769401de4897567244ea3c8dacf7f` |
| `freebird.report-template.f-04-09` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-09 | `1b70378c9835d7d33f98fe931241f477ea039afb` |
| `freebird.report-template.f-04-10` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-04-10 | `425b24ff8207fd6d6a7cdb090e6240666cff092b` |
| `freebird.report-template.f-05-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.report-template.f-05-01-ecb | `b8c1cc1b91835d4024d50d6fa2be86cbdd61afe0` |
| `freebird.report-template.f-07-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-07-01 | `82eb7bc6d379fda71ebbf717107ab6612b7ff115` |
| `freebird.report-template.f-07-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-07-02 | `bf3290df686f91bea66887231daa4313ebb4ba96` |
| `freebird.report-template.f-08-01-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-08-01-a | `ab930b02928aff1f98cabe3e9adc004b457a62c2` |
| `freebird.report-template.f-08-01-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-08-01-b | `754d9c76674f223f6f645cab9cd8a82306ae32a1` |
| `freebird.report-template.f-08-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-08-02 | `fac8c52a1f1b9969b281e933e8c9c396bbdea69a` |
| `freebird.report-template.f-09-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-09-01 | `37b0633d1ae8c3589ea7adf4d3197ca179d8c8c4` |
| `freebird.report-template.f-09-01-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-09-01-1 | `a3d35f23e662cb8df94812111cce6cd3e4519787` |
| `freebird.report-template.f-09-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-09-02 | `5704b8bcdeece31f9ceca3456f33778852c2c2d5` |
| `freebird.report-template.f-10-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-10-00 | `e26056fa54d3909fcf268876c7a26ea0afb61d5e` |
| `freebird.report-template.f-11-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-11-01 | `3788696cead91998935be2a4476bc34f2ce0c558` |
| `freebird.report-template.f-11-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-11-02 | `67d036a5c429026beb887c88b4446ceb3b635bc0` |
| `freebird.report-template.f-12-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-12-02 | `1d36ee2ca7d3f9c22c13fb4d149cbfa402cfa5ce` |
| `freebird.report-template.f-13-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-13-01 | `1dfe5ae38217348e54c4124b531da3a8a5a232c7` |
| `freebird.report-template.f-13-03-1-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-13-03-1-a | `9f84e24a443dfbf62ecc317f49eae31f54028b23` |
| `freebird.report-template.f-13-03-1-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-13-03-1-b | `797bd3999fc908d1c16c97bda5e68d547d0b7b4c` |
| `freebird.report-template.f-14-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-14-00 | `8b6e071c0ff511171c852fdd27558ee8dfff7854` |
| `freebird.report-template.f-15-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-15-00-a | `47d75f57aa80f86f46c10604cae016710fb010ba` |
| `freebird.report-template.f-15-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-15-00-b | `a2830b2906b5f43510210eb6473c53f08208ad89` |
| `freebird.report-template.f-18-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-00-a | `b00bc9951cf9be19ae61f75906322c62dfa867cd` |
| `freebird.report-template.f-18-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-00-b | `ad1c2a1bedc8cf29e46302cb9c35457714076db2` |
| `freebird.report-template.f-18-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-00-c | `ee284f11dfa33a656218da2c1c93b96bcbd6f3db` |
| `freebird.report-template.f-18-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-00-d | `d8d611df75c6c1bd7be5f82b26b02c189e618659` |
| `freebird.report-template.f-18-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-00-e | `c71194c7c495f0def905044009e4aa0008d2aae4` |
| `freebird.report-template.f-18-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-02-a | `161579d2670744c76a690a058d79512b54ecf730` |
| `freebird.report-template.f-18-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-02-b | `b7a362cbeddbdc4e6a9b2ba112bcc9a3505c8f1f` |
| `freebird.report-template.f-18-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-18-02-c | `5ecaf8ce2dde10c66b09bc78e2232a660696a425` |
| `freebird.report-template.f-19-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-19-00-a | `44967acc6f40cd2de3a0132952b4e1cb911826ab` |
| `freebird.report-template.f-19-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-19-00-b | `00e6c6cc629f468ef9716cf756909fd96a0743f6` |
| `freebird.report-template.f-19-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-19-00-c | `8186b20cf224c3445311b1baae00638485192734` |
| `freebird.report-template.f-19-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-19-00-d | `713d1bbefbd5d6805000e5de9ca6acc76140efb7` |
| `freebird.report-template.f-19-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-19-00-e | `bd0925ba5356dfa304d1f5d5541b699e2540feb0` |
| `freebird.report-template.f-20-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-20-01 | `4c79ee7d4cbf0be52e741c1b98eb86b27172acca` |
| `freebird.report-template.f-20-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-20-02 | `a8939de9c2dbf212538cfc1b09e5261ddb5ac4aa` |
| `freebird.report-template.f-20-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-20-04 | `65b52dd2a8d1a5a817453a2eb3a39737cabe2d32` |
| `freebird.report-template.f-20-05-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-20-05-a | `d73d51f47fee2a777e85f136afd2d7eb04c73821` |
| `freebird.report-template.f-20-05-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-20-05-b | `485e662c5527147b5724b0a6edbfc29d1ff43f11` |
| `freebird.report-template.f-20-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-20-06 | `028dc8f26d044127e02f24aea625b2cc7896f93d` |
| `freebird.report-template.f-23-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-23-02 | `c76759de9b035e02b08b2b4cccf3221c976fd67e` |
| `freebird.report-template.f-23-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-23-04 | `10a92897e21fc6629b8e63896676fe9dabf03033` |
| `freebird.report-template.f-25-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-25-02-a | `f757e9bfc6922fbe77ac6a2a0d21d8e0998e2571` |
| `freebird.report-template.f-25-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-25-02-b | `e3030c0394ad0f93f94e453c5e0c88624fca0abb` |
| `freebird.report-template.f-25-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-25-02-c | `3a63289151812bb9402bf6f5eae8859dd179c8b7` |
| `freebird.report-template.f-26-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-26-00-a | `ab7961152457491c54e256a7a8927c2503b5e637` |
| `freebird.report-template.f-26-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-26-00-b | `0a4e79d8ff6689ca1bbdb19985cc8491c7ec2a95` |
| `freebird.report-template.f-31-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-31-01 | `2462923e824aaf53564feb670f4733c070d86e92` |
| `freebird.report-template.f-40-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-40-01 | `c444d8e0035d8810d1c71fb51f13d07295873cb5` |
| `freebird.report-template.f-41-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-41-01 | `be71c5cf9c2169bbccae9f66d50fa0387f226d35` |
| `freebird.report-template.f-42-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.report-template.f-42-00 | `4700366b4f978d5f4abd7f3b525195181f611252` |
| `freebird.semantic-integration-extensions.finrep` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integration-extensions.finrep | `d1b28a96155996896b0da1cc5d088c3a1698e190` |
| `freebird.semantic-integrations.f-01-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-01-01 | `9dd05837477a178596d056aa84c7555b64ca7094` |
| `freebird.semantic-integrations.f-01-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-01-02 | `298e7af2f8736aa3847fa854e2bac52b3bac6c71` |
| `freebird.semantic-integrations.f-04-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-01-ecb | `636f7099efbb255f44c532c16d41cc5e167c7ce1` |
| `freebird.semantic-integrations.f-04-02-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-02-1 | `83b63dd5292ee496bcdc27851794b08e57b4b9e1` |
| `freebird.semantic-integrations.f-04-02-2` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-02-2 | `2803354bce4f18c99d6fabdf54124fa1f70e30a0` |
| `freebird.semantic-integrations.f-04-03-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-03-1 | `1a02c702e932e7a7f9dedb692f13bcad58c7a02a` |
| `freebird.semantic-integrations.f-04-04-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-04-1 | `487f636bb201a0905eefe3f9b3f7b26fc41d89d6` |
| `freebird.semantic-integrations.f-04-05` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-05 | `4e63b6c08e6eb8870567240344486746669f71cd` |
| `freebird.semantic-integrations.f-04-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-06 | `450aeb059f64dbdd2f7ffb64f8e02c78626eb25b` |
| `freebird.semantic-integrations.f-04-07` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-07 | `62d726d240a0d1083557b7f354cd291a30b9ce93` |
| `freebird.semantic-integrations.f-04-08` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-08 | `f9de2e0b839e0daf0bd8cca8e1bd0b3ec371e266` |
| `freebird.semantic-integrations.f-04-09` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-09 | `54e7612ef12defb9dea274453d1545f45b2ade8e` |
| `freebird.semantic-integrations.f-04-10` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-04-10 | `fe43fe5c2d7647e51de9909d92e6d5fb15b0adb9` |
| `freebird.semantic-integrations.f-05-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-05-01-ecb | `dd5e780741c64c00b6bcda76e68ded2f0ed37bf7` |
| `freebird.semantic-integrations.f-07-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-07-01 | `c244df7bc621517d2fa483dce881c6d3158105b7` |
| `freebird.semantic-integrations.f-07-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-07-02 | `a7294d2b8b46b8b8f6bf2d9de35d6dba0d408749` |
| `freebird.semantic-integrations.f-08-01-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-08-01-a | `3e7c4fa37b880acf83b27af60f5209a334ad1632` |
| `freebird.semantic-integrations.f-08-01-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-08-01-b | `5d6eb58f12b6a6f35ff56f650b8926840d116730` |
| `freebird.semantic-integrations.f-08-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-08-02 | `66042ac30e798c7125441ed57751962919dee1ef` |
| `freebird.semantic-integrations.f-09-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-09-01 | `5c17e709a2c35e8e80dd1e2643498eda81c10d3d` |
| `freebird.semantic-integrations.f-09-01-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-09-01-1 | `c660e9cbe9ce9573a2f6df39d9f1a25d452fd136` |
| `freebird.semantic-integrations.f-09-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-09-02 | `f2d47411f8ccf6bea662ad52715eb70bb3932bd3` |
| `freebird.semantic-integrations.f-10-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-10-00 | `db44bebf6b123ee5321735544fa5c43cb42acda9` |
| `freebird.semantic-integrations.f-11-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-11-01 | `9b475720f344c73e7188e465f7d89d1f2c83de6f` |
| `freebird.semantic-integrations.f-11-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-11-02 | `6a1ea35a8394b044d554402100aecf69a3e83ade` |
| `freebird.semantic-integrations.f-12-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-12-02 | `70919cc0206f58f024b0ea7f6153167e269d3cc8` |
| `freebird.semantic-integrations.f-13-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-13-01 | `d92ea54191f7dbf90a9821aa7c634e2d058fc862` |
| `freebird.semantic-integrations.f-13-03-1-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-13-03-1-a | `a09e37cdd0f4cb1391c0bedb6cdd9c708aadc0e2` |
| `freebird.semantic-integrations.f-13-03-1-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-13-03-1-b | `b7544ae077d36e8e631f045714d6124d8b4d3358` |
| `freebird.semantic-integrations.f-14-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-14-00 | `52418fb3d1dc35ea24e3d7360c627f46d0b6869d` |
| `freebird.semantic-integrations.f-15-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-15-00-a | `979e09a70b1de94e48b257f2c57052495e75e42c` |
| `freebird.semantic-integrations.f-15-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-15-00-b | `479100d2494728b45f9d4ce66c74f4bed5d455ec` |
| `freebird.semantic-integrations.f-18-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-00-a | `7571ec3edffa4829bdbedcc3138acffc00fb5703` |
| `freebird.semantic-integrations.f-18-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-00-b | `89112dd35ff37bc8f8bd1aa9b486db3292ae2042` |
| `freebird.semantic-integrations.f-18-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-00-c | `4643a3b09454ca43d42c938c52b562ee21b81a69` |
| `freebird.semantic-integrations.f-18-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-00-d | `1b373783d60769d4f0221ef7476d9e348f7e797f` |
| `freebird.semantic-integrations.f-18-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-00-e | `c5b7f406733475de2d6effd4ff0dcd63ba007628` |
| `freebird.semantic-integrations.f-18-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-02-a | `acad90c30573ad9f0b3f77e53252e4689916d905` |
| `freebird.semantic-integrations.f-18-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-02-b | `1858d26ed1db6d77ce12c4ef7fd353dc572b93c1` |
| `freebird.semantic-integrations.f-18-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-18-02-c | `8e9879c88fb1c7798d76daa3c9f2cd00f726d402` |
| `freebird.semantic-integrations.f-19-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-19-00-a | `1e36d1860ee16611ec8bc33c2313c76cfabeb4a5` |
| `freebird.semantic-integrations.f-19-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-19-00-b | `f467337a5e22ed919a26fe5ca2b3482f62889b72` |
| `freebird.semantic-integrations.f-19-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-19-00-c | `c3c8187719854e8667559b61ff344f6b55b74ece` |
| `freebird.semantic-integrations.f-19-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-19-00-d | `732237548925a73eeae8b7fb66495d90c9bec644` |
| `freebird.semantic-integrations.f-19-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-19-00-e | `d118e350911b376db843850ea11389d2b44849a0` |
| `freebird.semantic-integrations.f-20-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-20-01 | `eb11745298fbea7405721fafc5ed33628583b4e8` |
| `freebird.semantic-integrations.f-20-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-20-02 | `b547fb178cc079eda13d40eae6fb448c28ad1046` |
| `freebird.semantic-integrations.f-20-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-20-04 | `5c4cc6c1c2abfcb018a64a723c4e1c3723713d31` |
| `freebird.semantic-integrations.f-20-05-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-20-05-a | `9b4ee1d2f218bbcd0fe09245c66812f9e1102cd6` |
| `freebird.semantic-integrations.f-20-05-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-20-05-b | `58e4a6fd3c2000b0bead3defc62ada1b07275419` |
| `freebird.semantic-integrations.f-20-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-20-06 | `ac5ee0794904eb71ae4adde3dd33a8ed46d463ff` |
| `freebird.semantic-integrations.f-23-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-23-02 | `61eb782eaa02dcf959bf4f3a74d973cf9e427ad0` |
| `freebird.semantic-integrations.f-23-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-23-04 | `e30a61382bdd462b4a42b2727b8f2a10d2aa6285` |
| `freebird.semantic-integrations.f-25-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-25-02-a | `fbcdf605debe095523c300c1c7078ac85ff79891` |
| `freebird.semantic-integrations.f-25-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-25-02-b | `d3930b615bb3a4ec268e35ebcdf731fe28d0fe56` |
| `freebird.semantic-integrations.f-25-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-25-02-c | `6494c94aede3f4439c01860fa644b1e6857645c3` |
| `freebird.semantic-integrations.f-26-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-26-00-a | `6cc2e099e4ce9140b6d5e77f44e3a29d6088f901` |
| `freebird.semantic-integrations.f-26-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-26-00-b | `af0661a4d21e245a4d6b1c237cdb89639920d528` |
| `freebird.semantic-integrations.f-31-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-31-01 | `dd1a1ad2e711da839d0d0548da608812f7310544` |
| `freebird.semantic-integrations.f-40-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-40-01 | `0f6233c386d43252fa28b0f11364ab1a62feb1cb` |
| `freebird.semantic-integrations.f-41-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-41-01 | `463aba17b612190d23e2f953f778b22ab85a4631` |
| `freebird.semantic-integrations.f-42-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.f-42-00 | `e1e100cc2e29b400ee418932948c2748a03dc280` |
| `freebird.transformations.f-01-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-01-01 | `16645e398f9d805f008366d52392c99f17f00d6c` |
| `freebird.transformations.f-01-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-01-02 | `4d3cba2a51136ce65dc67cfb6343433136af1625` |
| `freebird.transformations.f-04-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-01-ecb | `f13c0bc9cd9e238a7a6a04d3b2118194f1e37297` |
| `freebird.transformations.f-04-02-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-02-1 | `f019868cc74fbc1afd4d0b545a9af276db305d46` |
| `freebird.transformations.f-04-02-2` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-02-2 | `a64430008bd25e4385f5a35870bd8ce89d3d74eb` |
| `freebird.transformations.f-04-03-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-03-1 | `815bfade7cfdb2862b43b4f32d4c774b31f2acdf` |
| `freebird.transformations.f-04-04-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-04-1 | `39e3628bb44f686cb6244bd2cef411f6e1377ffa` |
| `freebird.transformations.f-04-05` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-05 | `86d899e97f45e5f727529ea777952e26fa268331` |
| `freebird.transformations.f-04-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-06 | `8f7cd1ff018df0e40d1cc80dc9fec3e210651bc8` |
| `freebird.transformations.f-04-07` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-07 | `bbccd588287a5eb32140a370001cc795aa05cc9a` |
| `freebird.transformations.f-04-08` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-08 | `f361f6d37a5301147b26fd732530d3182ab93325` |
| `freebird.transformations.f-04-09` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-09 | `5d12c1855aff5867a29e2c862c4411229cb9051e` |
| `freebird.transformations.f-04-10` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-04-10 | `a137685b6258c657b329bc900f6656b15fa1386c` |
| `freebird.transformations.f-05-01-ecb` | `0.1.4` | https://github.com/FreeBIRDHub/freebird.transformations.f-05-01-ecb | `b789acfa8e6a996a23e72c15a915e7f4e33a8af1` |
| `freebird.transformations.f-07-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-07-01 | `6fb16976853438ce9a0c1e1410a3fe1546708fdd` |
| `freebird.transformations.f-07-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-07-02 | `b9e2c2691f2a1cbbf27a8b494e317388c356633d` |
| `freebird.transformations.f-08-01-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-08-01-a | `868ab0d54139f7ebedecc73945d261d11918edda` |
| `freebird.transformations.f-08-01-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-08-01-b | `9df3e35a3fa7e0469a52b82a2e27f69596730ec2` |
| `freebird.transformations.f-08-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-08-02 | `c2b2784210b3388e8d1563a4e6dcfaad29bdad92` |
| `freebird.transformations.f-09-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-09-01 | `e8032987cd5287e4fb78d8ee79f73428751c6320` |
| `freebird.transformations.f-09-01-1` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-09-01-1 | `ca2f94914a560403da58b267a1b7408f74e365b4` |
| `freebird.transformations.f-09-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-09-02 | `950e06124cbf43102c0c4eda80e2ebb010ea2ace` |
| `freebird.transformations.f-10-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-10-00 | `19db39948bb630ef9e1c532124856b4853227c0e` |
| `freebird.transformations.f-11-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-11-01 | `80e59ba4da80308dacc18a6494cfaff5cd43653a` |
| `freebird.transformations.f-11-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-11-02 | `537d6f319d8066900299b2aeb1d7f790aa385432` |
| `freebird.transformations.f-12-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-12-02 | `b9ad0565dacc11da7415be168be654079b1175da` |
| `freebird.transformations.f-13-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-13-01 | `0f4fff41a9b80b89833f40dd3a1706b3775aebde` |
| `freebird.transformations.f-13-03-1-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-13-03-1-a | `ad314bcb66d9e49aafc80ffa5b10df107b0ba770` |
| `freebird.transformations.f-13-03-1-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-13-03-1-b | `b3211d095294e2e40f9c891a174369b82e4793b4` |
| `freebird.transformations.f-14-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-14-00 | `41e1e8f1046adf5e548616902ae4ff0a201dfe73` |
| `freebird.transformations.f-15-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-15-00-a | `f6bd6143e130945a80f89cb57e16e2fea231f6f5` |
| `freebird.transformations.f-15-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-15-00-b | `437baedd986c2142b6e3ee1a6b0e7016abe8c4ad` |
| `freebird.transformations.f-18-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-00-a | `bcec554ade54f03157c801184a0121ce81abb0ba` |
| `freebird.transformations.f-18-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-00-b | `f2186bdd4e552ef46be5ceffd93a81ff683b4abb` |
| `freebird.transformations.f-18-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-00-c | `fff58d93d598eba97e417d8b4620fdfd5d584b3c` |
| `freebird.transformations.f-18-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-00-d | `7d68cb395947b7d2e1c516483bb36fd2e5e70d0e` |
| `freebird.transformations.f-18-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-00-e | `3971a6f1fe5cb48cab6ace01230c8063b2a2b3ee` |
| `freebird.transformations.f-18-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-02-a | `158bc0b29e2a1ab1701f3d7b1355c5282556f6e8` |
| `freebird.transformations.f-18-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-02-b | `64f525656eb1eaf51b04aa409b3efb279fa1dc3a` |
| `freebird.transformations.f-18-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-18-02-c | `c726b98944f79c3a62512226d9b13abdae213d53` |
| `freebird.transformations.f-19-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-19-00-a | `84965f38f574ca4732f5de2fbfab9ec32287f8da` |
| `freebird.transformations.f-19-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-19-00-b | `0725e6c894eb187c636641bbae1599b3f06d6be6` |
| `freebird.transformations.f-19-00-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-19-00-c | `371398111a96e7e81c5481bea5f3b7e40fa0cfd3` |
| `freebird.transformations.f-19-00-d` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-19-00-d | `80b8ede113101dc0ae6e66e58bd34770733299a5` |
| `freebird.transformations.f-19-00-e` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-19-00-e | `1db6c24c084c0fe2f9774d887c4525ce7f59ad5b` |
| `freebird.transformations.f-20-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-20-01 | `5d472d77d06844a7a8f245eb552551190eaa28df` |
| `freebird.transformations.f-20-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-20-02 | `c0bd90fac1a62eaabd38b0c11a232bbf7bf47ba2` |
| `freebird.transformations.f-20-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-20-04 | `3a69909de928050377660a0e238463ad610f64d5` |
| `freebird.transformations.f-20-05-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-20-05-a | `1d86416da0b344769a7623c34d881399ed5e5704` |
| `freebird.transformations.f-20-05-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-20-05-b | `b4de0f33fa35704425df5bd47b5f8b679a503163` |
| `freebird.transformations.f-20-06` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-20-06 | `d1b59b34484a4d498a0f610dc861ff902c144b01` |
| `freebird.transformations.f-23-02` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-23-02 | `69164b9bb55208b3669c8e7d0075222d86e7500e` |
| `freebird.transformations.f-23-04` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-23-04 | `93eec4444eca5403a666317b2b9cda431b5d3780` |
| `freebird.transformations.f-25-02-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-25-02-a | `97938a59ff2acd722152271fa0d650a36e972ccf` |
| `freebird.transformations.f-25-02-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-25-02-b | `2e1be3410fa5685a11e4974db5b3025d4f7ec52a` |
| `freebird.transformations.f-25-02-c` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-25-02-c | `b07aac098d8f7d8f14f966af2bae400d00baedd9` |
| `freebird.transformations.f-26-00-a` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-26-00-a | `890044420a99aff6a71d162b935d1bc8551dcd83` |
| `freebird.transformations.f-26-00-b` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-26-00-b | `7df42c95be207b3d9be9ce157be6b5f231decab1` |
| `freebird.transformations.f-31-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-31-01 | `66f88c851995a1a2b23b7cff9644cde4b5dc175e` |
| `freebird.transformations.f-40-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-40-01 | `471419b061fbcde2fff7a3318944d628dad22f8f` |
| `freebird.transformations.f-41-01` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-41-01 | `b865e33d0cc8182c8fcec43bdae78510842dfba0` |
| `freebird.transformations.f-42-00` | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.transformations.f-42-00 | `a0b6103bfd29658ce4b109c0e16668ddcb716aca` |
| `freebird.configuration.finrep` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.configuration.finrep | `7b55e5d63ac14964b06e3743455549f8d2fe63a0` |
| `freebird.input-layer.eil` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.input-layer.eil | `9955487417880ef1da692513277766745580d6d6` |
| `freebird.manual-derivations.shared` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.manual-derivations.shared | `933422d2740e2cf401d4c70d635e9f541ef8a5fe` |
| `freebird.non-reference-definition-extensions.finrep` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.non-reference-definition-extensions.finrep | `f1ed2f04bef792abb462d9fa4409cccea58ddeb1` |
| `freebird.non-reference-definitions.finrep` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.non-reference-definitions.finrep | `54f17d873d78708da25fa502b3e9ff099b66b591` |
| `freebird.reference-definition-extensions.shared` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-definition-extensions.shared | `36716f8864a920074fe603e302552fb113d79745` |
| `freebird.reference-definitions.shared` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.reference-definitions.shared | `7dff279229ecbe84f5ff60ba61ce6ea1a0a47d92` |
| `freebird.semantic-integrations.shared` (reused from v0.9.22) | `v1.3.0` | https://github.com/FreeBIRDHub/freebird.semantic-integrations.shared | `68663eaaaae8fe882d0de9e47281322212a209c9` |

## Comparison with v0.9.22

Each reused module against this import's own content for it, in rows (the surrogate `ID` column left out), recomputed on this release's content (16 December 2026). Rows only ours are what the `-extensions` modules carry; the reused modules stay as v0.9.22 publishes them.

| v0.9.22 module | ours | files equal | files differ | only theirs / only ours (files) | rows equal | only ours | only theirs | differ |
|---|---|---|---|---|---|---|---|---|
| freebird.configuration.finrep | yes | 0 | 4 | 3 / 4 | 95 | 425 | 0 | 0 |
| freebird.input-layer.eil | yes | 3 | 5 | 0 / 0 | 3720 | 2047 | 0 | 0 |
| freebird.manual-derivations.shared | yes | 1 | 2 | 3 / 0 | 1 | 1164 | 0 | 1 |
| freebird.non-reference-definition-extensions.finrep | yes | 4 | 0 | 0 / 0 | 20752 | 0 | 0 | 0 |
| freebird.non-reference-definitions.finrep | yes | 7 | 0 | 0 / 0 | 29595 | 0 | 0 | 0 |
| freebird.reference-definition-extensions.shared | yes | 0 | 4 | 0 / 0 | 11967 | 11333 | 0 | 12600 |
| freebird.reference-definitions.shared | yes | 12 | 2 | 0 / 0 | 13824 | 2 | 2 | 57 |
| freebird.semantic-integrations.shared | yes | 1 | 5 | 0 / 0 | 129 | 3509 | 0 | 0 |

## Changes in v0.1.7

2 of 254 modules are re-published as v0.1.7; the others keep their earlier pins. What changed in both is the `@lineage` dependencies their derivations declare: each now names the attribute path the derivation walks to reach a value, not the ECB table id the rule reads it in. The values the derivations compute are unchanged.

| module | what changed |
|---|---|
| `freebird.generated-python.derivations` | content: artefacts/derivation_files/generated_from_logical_transformation_rules/ASST_PL_INSTRMNT_ASSGNMNT_TRNSFRRD_AMNT_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/CLLTRL_RL_PRTCTN_VL_TYP_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/CRDT_FCLTY_DFLT_STTS_DRVD_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/CRDT_FCLTY_TM_PST_DU_BND_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/CRDT_FCLTY_TRNSFR_IMPRMNT_STGS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/CSH_HND_IFRS_TYP_FNNCL_ASST_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/DBT_SCRTY_ISSD_TYP_FNNCL_LBLTY_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/EXCHNG_TRDBL_DRVTV_PSTN_RL_ACCMLTD_CHNG_NGTV_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/EXCHNG_TRDBL_DRVTV_PSTN_RL_GRSS_CRRYNG_AMNT_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/EXCHNG_TRDBL_DRVTV_PSTN_RL_TM_SNC_INTL_RCGNTN_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/EXCHNG_TRDBL_DRVTV_PSTN_RL_TYP_FNNCL_ASST_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/EXCHNG_TRDBL_DRVTV_PSTN_RL_TYP_FNNCL_LBLTY_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_ACCMLTD_CVRG_RT_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_CLLTRL_ASSGNMNT_CLLTRL_VL_UNCPPD_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_CMMRCL_RL_ESTT_LN_INDCTR_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_ACCMLTD_CHNG_NGTV_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_ACCMLTD_PRTL_WRTFFS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_ACCMLTD_TTL_WRTFFS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_DFLT_STTS_DRVD_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_GRSS_CRRYNG_AMNT_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_PRTCTN_VL_TYP_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_PRTCTN_VL_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_SRC_ENCMBRNC_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_TM_PST_DU_BND_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_TM_SNC_INTL_RCGNTN_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_TRNSFR_IMPRMNT_STGS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_TYP_FNNCL_ASST_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INSTRMNT_RL_TYP_FNNCL_LBLTY_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INVSTMNT_PRPRTY_TKN_PSSSSN_ACCMLTD_CHNG_NGTV_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/INVSTMNT_PRPRTY_TKN_PSSSSN_TM_SNC_INTL_RCGNTN_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_CLLTRL_RCVD_ASSGNMNT_CLLTRL_VL_UNCPPD_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_ACCMLTD_CVRG_RT_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_ACCMLTD_PRTL_WRTFFS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_ACCMLTD_TTL_WRTFFS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_DFLT_STTS_DRVD_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_GRSS_CRRYNG_AMNT_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_NGAAP_FDCRY_ITM_SRC_ENCMBRNC_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_SRC_ENCMBRNC_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_TKN_PSSSN_ACCMLTD_CHNG_NGTV_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_TKN_PSSSN_SRC_ENCMBRNC_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_TKN_PSSSN_TM_SNC_INTL_RCGNTN_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_TRNSFR_IMPRMNT_STGS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_BLNC_SHT_RCGNSD_SCRTY_PSTN_PRDNTL_PRTFL_ACCNTNG_CLSSFCTN_ASSGNMNT_TYP_FNNCL_ASST_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_NN_BLNC_SHT_RCGNSD_SCRTY_PSTN_CLLTRL_RCVD_ASSGNMNT_CLLTRL_VL_UNCPPD_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_SHRT_BLNC_SHT_RCGNSD_SCRTY_PSTN_SHRT_PSTN_ACCNTNG_CLSSFCTN_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/LNG_SHRT_BLNC_SHT_RCGNSD_SCRTY_PSTN_TYP_FNNCL_LBLTY_INSTRMNT_ANNX_V_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/PRTY_OBSRVD_AGNT_INDCTR_ANCRDT_RPRTNG_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/RPRCHS_TRNSCTN_NN_BLNC_SHT_RCGNSD_SCRTY_PSTN_ASSGNMNT_PRTCTN_VL_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/SCRTY_EXCHNG_TRDBL_DRVTV_TM_PST_DU_BND_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/SYNTHTC_SCRTSTN_AMNT_DRCGNSD_CPTL_PRPS_derived.py, artefacts/derivation_files/generated_from_logical_transformation_rules/TRDTNL_SCRTSTN_AMNT_DRCGNSD_CPTL_PRPS_derived.py, module.json |
| `freebird.manual-derivation-extensions.finrep` | content: module.json, resources/derivation_files/manually_generated/LNG_SHRT_BLNC_SHT_RCGNSD_SCRTY_PSTN_SHRT_PSTN_ACCNTNG_CLSSFCTN_derived.py |

## Changes in v1.0.1

The eight F 04.01 and F 05.01 modules drop the `-ecb` suffix. Each `freebird.<kind>.f-04-01-ecb` and
`freebird.<kind>.f-05-01-ecb` v1.0.0 is published, unchanged, as `freebird.<kind>.f-04-01` and
`freebird.<kind>.f-05-01` v1.1.0 in the plain repository, and this release pins those. Every artefact is
byte-identical to the -ecb module's v1.0.0; only module names, versions and commit pins differ. The plain
repositories' earlier content (up to v1.0.0, from the eil67 line) was pinned only by
`freebird.report-release.corep_finrep`, now archived, so nothing pins two modules of the same name. The
`-ecb` repositories are archived; their tags still resolve.

| Was | Now |
| --- | --- |
| `freebird.reference-output-layer.f-04-01-ecb` v1.0.0 | `freebird.reference-output-layer.f-04-01` v1.1.0 (`15bed931852d`) |
| `freebird.reference-output-layer.f-05-01-ecb` v1.0.0 | `freebird.reference-output-layer.f-05-01` v1.1.0 (`c5f715204189`) |
| `freebird.report-template.f-04-01-ecb` v1.0.0 | `freebird.report-template.f-04-01` v1.1.0 (`4ea546afe728`) |
| `freebird.report-template.f-05-01-ecb` v1.0.0 | `freebird.report-template.f-05-01` v1.1.0 (`f70b759f4c34`) |
| `freebird.semantic-integrations.f-04-01-ecb` v1.0.0 | `freebird.semantic-integrations.f-04-01` v1.1.0 (`8cceab99534e`) |
| `freebird.semantic-integrations.f-05-01-ecb` v1.0.0 | `freebird.semantic-integrations.f-05-01` v1.1.0 (`c0c59f6de3d6`) |
| `freebird.transformations.f-04-01-ecb` v1.0.0 | `freebird.transformations.f-04-01` v1.1.0 (`3dc18be9e9ad`) |
| `freebird.transformations.f-05-01-ecb` v1.0.0 | `freebird.transformations.f-05-01` v1.1.0 (`9cb7ea8a8efb`) |

No other module changes: the other 246 dependencies keep their v1.0.0 pins.

## Changes in v1.3.0

v1.3.0 republishes v1.2.1 with a single-commit history. Module versions, dependency pins and documentation are updated; no artefact changes.

## Changes in v1.2.1

v1.2.1 publishes every active FreeBIRDHub module at one version, each pinning its dependencies to their v1.2.1 commits, and adds the Apache License 2.0 to every repository as LICENSE. Content changes: the copyright and EPL-2.0 header comment is removed from the 51 Python files of freebird.generated-python.derivations and from the short-position derivation in freebird.manual-derivation-extensions.finrep and its copy in freebird.manual-derivation-extensions.f-04-01-f-05-01; and freebird.transformations.f-05-01 drops F 05.01's two TYP_INSTRMNT_147 stub rules on TYP_FNNCL_ASST_INSTRMNT_ANNX_V with their 2 cube links, 8 cube structure item links and 8 value routines. No other artefact changes.
