# Response to Examiner Comments on the STRATA Dissertation

Dear Examiner,

Thank you for the careful and constructive review of the STRATA dissertation. The comments identified places where the manuscript did not sufficiently distinguish measured results from simulations, estimates, architectural specifications, and future work. The dissertation has been revised point by point. In particular, claims have been narrowed where the retained experimental evidence does not support a stronger conclusion; no missing measurements or sample counts have been reconstructed or inferred.

The responses below describe the changes in the revised dissertation.

## M-01. Experimental conditions for ciphertext compression and reuse

**Response.** The manuscript now separates two experiments that were previously described too closely together.

1. The functional KEM check used the PQClean Kyber512 implementation, including its random-byte provider, to generate a key pair and fresh encapsulation randomness. The resulting 768-byte ciphertext was decapsulated, and equality of the two 32-byte shared secrets was checked.
2. The delivery/compression study was a separate controlled retained-buffer simulation. A 768-byte reference buffer was retained at both endpoints, a subsequent Kyber-sized buffer was produced through controlled byte mutation, the delta was XOR-encoded and compressed, and the receiver decompressed the delta and XORed it with the same reference to reconstruct the complete input.

The revised text explicitly states that the compression cases were not produced by repeated independent Kyber512 encapsulations with fresh randomness. Exact byte recovery and shared-secret agreement are reported only for the functional reconstruction path actually exercised. The 410-of-768-byte result and the corresponding 46.6% payload reduction are therefore limited to the correlated retained-buffer condition; no compression or fragment-reuse gain is claimed across independent encapsulations.

**Locations revised.** Chapter 4, Plane B and the identity/KEM experimental setup; Chapter 5, quantum-resilient identity and key-delivery evaluation; English and Korean abstracts; Chapter 6 conclusions and limitations.

## M-02. Consensus fault-tolerance assumptions

**Response.** The revised dissertation distinguishes availability failures from Byzantine behaviour. The measured degradation cases concern validator crash, omission, and communication unreachability. Progress continues only while the reachable authority weight satisfies the configured acceptance threshold. These results are no longer presented as evidence of resistance to malicious signing or equivocation.

The weighted acceptance rule and Equation (4.10) are now stated together with their assumptions: authenticated validator identities, bounded adversarial authority weight, honest quorum intersection, deterministic validation, and non-equivocation. The text also explains that the equation is an availability bound under unavailable weight, not a complete Byzantine fault-tolerance proof.

The comparison between PureChain and Fabric has been narrowed to architectural role correspondence. Fabric Raft addresses crash and communication failures among orderers, whereas the PureChain rule depends on authenticated authority weights and the stated threshold assumptions. The two are not treated as providing equivalent adversarial resistance.

**Locations revised.** Chapter 4, system model and consensus/coordination stratum; Chapter 5, fault-degradation discussion and two-substrate comparison; Chapter 6 conclusions.

## M-03. Implementation scope and integrated evaluation

**Response.** The dissertation now classifies the STRATA functions as implemented and connected, evaluated separately, simulated, or design-only. The behavioural model and its permissioned-ledger path form the implemented connected subsystem. The Kyber512 functional check and retained-buffer delivery study are separate component experiments. The identity-to-ledger revocation bridge is specified architecturally but was not implemented.

Accordingly, the revised dissertation does not describe the evidence as a single integrated identity-to-public-ledger STRATA experiment. Claims in the abstract, comparison tables, evaluation chapter, and conclusion now use “component”, “subsystem”, or “design” consistently. The comparison tables also expose implementation status instead of treating specified capabilities as fully demonstrated capabilities.

**Locations revised.** Chapter 4, implementation and evidence-status tables; Chapter 5, component comparisons and scope statements; English and Korean abstracts; Chapter 6 conclusions.

## M-04. Reproducibility of the data and evaluation procedure

**Response.** The revised methodology identifies the public dataset sources, the internally generated statistical dataset, preprocessing, within-source training/test procedures, the five-client federation, and the retained software environment. It also distinguishes the data sources and training regimes used in the component publications.

The manuscript now states explicitly that a separate model was trained and evaluated within each dataset. The reported range of results is not evidence that a model trained on one dataset generalises to another dataset. No cross-dataset transfer experiment was performed.

Some reproducibility material was not retained: exact split indices for the CIC evaluation, fitted preprocessing artefacts, and complete client-level class histograms. These values have not been invented or reconstructed. Their absence is disclosed as a limitation, and the future-work section specifies the artefacts that must be published in a reproducible extension: processed matrices, preprocessing objects, random seeds, split indices, and per-client class counts.

**Locations revised.** Chapter 4, data provenance, preprocessing, split procedure, client distribution, and experimental environment; Chapter 5, interpretation of the detection results; Chapter 6 limitations.

## M-05. Calculation of detection metrics

**Response.** The revised evaluation defines the classification basis and aggregation used for each reported metric. It distinguishes binary normal-versus-attack results from multiclass results and identifies whether values are source-reported, macro-aggregated, weighted, or derived from the retained data.

Where retained counts permit reproduction, the revised chapter supplies class support and confusion information. Where the original absolute confusion counts and class supports were not retained, the manuscript provides only the available normalised matrix and states that the source-reported false-positive and false-negative rates cannot be reconstructed from it. The dissertation no longer implies exact reproducibility where the required counts are unavailable.

Table 5.1, Figure 5.2, their captions, and the surrounding discussion now use the same classification basis and aggregation terminology.

**Locations revised.** Chapter 5, metric definitions, detection-results tables, confusion-matrix discussion, and research-question summary; Chapter 6 conclusions.

## M-06. Latency measurement boundaries

**Response.** The revised dissertation identifies separate implementations and timing boundaries for the three principal latency values.

- **0.11 s:** submission of an already validated model-update transaction to commitment on the PureChain permissioned layer. This excludes inference, training, aggregation, epoch waiting, relay, and public anchoring.
- **1.8 ± 0.2 s:** anomaly decision to confirmation of the updated device status on the permissioned Fabric ledger, including the two signed chaincode updates used by that experiment. This is permissioned-ledger revocation confirmation, not public confirmation.
- **2.1 s:** the separately reported cross-chain relay interval under the stated stable-network condition.

The source-reported Ethereum-side confirmation value of 13.7 s is also presented separately. Although the source specifies a three-block public confirmation rule, the retained report does not establish whether 13.7 s is a per-block value or the complete wait. The dissertation therefore does not construct an unsupported end-to-end anomaly-to-public-finality latency by adding these values.

**Locations revised.** Chapter 4, timing definitions and experimental setup; Chapter 5, ledger, relay, and isolation evaluation; abstracts and Chapter 6 conclusions.

## M-07. Resource and communication costs

**Response.** The revised dissertation separates three memory concepts.

- The 41,762 parameters require 0.167 MB under float32 encoding; this is calculated parameter storage only.
- Peak inference memory below 0.6 MB is identified as a source estimate, not an instrumented RAM trace.
- Training memory, including gradients, optimiser state, saved activations, framework workspace, and batch storage, was not measured.

The reported 3.1 ms inference latency and 6–9% processor occupancy at 50 inferences/s are attributed to an ARM Cortex-A53 environment. The exact board, clock, batch configuration, and repetition count were not retained and are disclosed as limitations. The 0.42 mJ value is now labelled an estimate derived from FLOPs and an assumed energy factor, not an instrumented power measurement.

Communication accounting now uses an explicit commitment policy. Under the reported policy of one aggregate metadata commitment per round, total traffic is `n × 167 kB + 180–220 bytes`. The metadata share is approximately 0.108–0.132% for one client, 0.022–0.026% for the evaluated five-client round, and 0.011–0.013% for ten clients. Across five clients and twenty rounds, this gives 16.7 MB of model updates and 3.6–4.4 kB of aggregate-commit metadata. The text also reports the alternative per-client commitment accounting, under which metadata would total 18–22 kB over the same twenty rounds. The former 0.13% headline is retained only as a rounded upper bound, not as the measured five-client share.

**Locations revised.** Chapter 4, experimental environment; Chapter 5, resource metrics, resource table, comparisons, and communication calculation; English and Korean abstracts; Chapter 6 conclusions and future work.

## M-08. Scope of the equations and conclusions

**Response.** Equation (4.1) is now identified as a conceptual design objective. The dissertation did not execute a numerical search over assignments, fit the objective weights, construct a Pareto frontier, or prove global optimality. The equation formalises the placement rationale used to construct the evaluated realisations; it is not presented as an optimisation problem empirically solved by the thesis.

Proposition 4.4 now includes both count-triggered and timeout-triggered epoch closure. For a positive approximately constant arrival rate, the idealised routine write rate is the maximum of the count-driven rate and the timeout-driven rate. Proof size is expressed using the number of leaves actually accumulated in the epoch rather than assuming every epoch reaches the count bound. The anchoring algorithm has also been corrected so timer expiry is an event capable of closing a non-empty epoch even when no new record arrives; empty timeouts do not create commitments.

Theorem 4.2 is now limited to conditional Merkle membership and integrity verification for a supplied record and authentication path, assuming collision resistance and an immutable public commitment. It does not prove availability of the record or path, truth of the original content, confidentiality, timely anchoring, or safety of the permissioned consensus.

Finally, the trilemma and substrate claims have been narrowed. The two realisations show that the same role assignment and digest-only boundary can be instantiated on the two evaluated substrate pairs. They do not prove independence from every ledger substrate, equivalent adversarial resistance, or universal resolution of the blockchain trilemma. The conclusion is now framed as evidence that trust partitioning is a feasible design response at the measured operating points.

**Locations revised.** Chapter 4, design objective, Theorem 4.2, Proposition 4.4, and anchoring algorithm; Chapter 5, two-substrate and trilemma sections; Chapter 6 conclusions.

## M-09. Adversarial robustness and privacy claims

**Response.** The revised dissertation explicitly states that model-size and tensor-dimension checks reject malformed or structurally incompatible updates but cannot detect a correctly shaped poisoned update from an authorised client. No poisoning-defence experiment was performed. Authentication, provenance, and role-based access control provide admission control and attribution; they do not make an authorised participant honest.

The privacy discussion now distinguishes raw-data locality from update privacy. Federated training keeps raw input records on the originating client, but individual model updates remain visible to the aggregator and may leak information through gradient inference or model inversion. Authenticated or encrypted transport protects a channel against outside observers but does not hide an update from its authorised recipient. No inference-attack experiment was performed.

Secure aggregation and differential privacy were not implemented and remain future work. The lattice KEM path was evaluated separately and is not described as private aggregation for the federated experiment. Post-quantum signatures for validator blocks and device credentials were also not implemented; signature-family selection and measurement of storage, latency, and energy costs remain future work.

**Locations revised.** Chapter 4, federated-training admission checks, cross-cutting planes, and cryptographic migration-status table; Chapter 5, adversarial and privacy evaluation; Chapter 6 future work.

## Closing statement

The revised dissertation now distinguishes measured, calculated, estimated, simulated, separately evaluated, specified, and future-work results. Where the original experimental record cannot support reconstruction—particularly exact split indices, client histograms, absolute confusion counts, full hardware conditions, and end-to-end public-finality timing—the revised text reports that limitation directly and narrows the corresponding conclusion.

Thank you again for the comments, which have materially improved the precision, reproducibility, and evidential alignment of the dissertation.

Sincerely,

Chimeremma Sandra Amadi
