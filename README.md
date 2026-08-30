# **Genetically Predicted Expression of a PI3K–AKT/Neurocardiac Module in Atrial Fibrillation, With Gene-Level Convergence at BDNF: Implications for Stress-Gated Arrhythmia Risk**

## **Abstract**

**Background:** Atrial fibrillation is the most common sustained cardiac arrhythmia and an important cause of stroke, heart failure, hospitalization, and reduced quality of life. Although genome-wide association studies have established a substantial polygenic contribution to AF, the clinical relevance of the associated molecular programs remains incompletely defined. Post-traumatic stress disorder, insomnia, and related stress exposures have also been associated with earlier AF, particularly in veteran populations. We investigated whether AF-associated genetically predicted expression was enriched within a pathway space related to PTSD epigenetic findings.

**Methods:** S-PrediXcan results from a large AF genome-wide association study were evaluated in heart atrial appendage, left ventricle, and whole blood. Gene-level Z scores were aggregated within 41 KEGG pathways that had previously emerged from GSE76401-derived PTSD-epigenetic gene lists. Enrichment was assessed using Stouffer aggregation, competitive gene-set permutation, Wilcoxon testing, and cross-pathway Benjamini–Hochberg false-discovery-rate correction. Pathway redundancy, tissue dropout, gene-level bootstrap stability, leave-one-out influence, influence-adjusted scores, and recurrence-matched PTSD-panel permutation tests were also examined.

**Results:** PI3K–AKT signaling was the only pathway to survive cross-pathway FDR correction, with Stouffer Z \= 7.22, permutation p \= 0.0012, and FDR \= 0.049. Twenty-five pathway annotations were prioritised and collapsed into approximately 22 redundancy clusters. Two cluster representatives survived cluster-level FDR: PI3K–AKT and dopaminergic synapse. Seven pathways met the prespecified internal CORE/robustness composite. The PI3K–AKT signal was distributed across shared RTK, RAS/MAPK, G-protein, IL6R, and ERBB2-related genes rather than being confined to PI3K-specific components. PTSD-literature genes were not enriched after recurrence matching, with p \= 0.499. BDNF was the leading individual convergence candidate; CREB3 was exploratory and AF-weak.

**Conclusions:** Within a PTSD-proximal KEGG library, AF TWAS supports a distributed remodeling and neurocardiac expression architecture rather than a single causal pathway or shared PTSD–AF genetic program. The findings are compatible with an environment-gated model in which inherited AF susceptibility establishes a cardiac substrate and sleep, autonomic, inflammatory, and trauma-related exposures influence its clinical expression. BDNF should be treated as a validation candidate, not as an established biomarker or therapeutic target.

**Keywords:** atrial fibrillation; transcriptome-wide association study; PI3K–AKT; autonomic nervous system; post-traumatic stress disorder; BDNF; atrial remodeling; precision medicine

## **1\. Introduction**

### **1.1 The clinical problem that genetics has not closed**

Atrial fibrillation is a common and progressive cardiac disorder with consequences that extend well beyond an irregular pulse. It is associated with ischemic stroke, heart failure, hospitalization, cognitive decline, and mortality. Its prevalence increases with age and with the accumulation of hypertension, obesity, diabetes, sleep-disordered breathing, structural heart disease, and other cardiovascular conditions \[1,2\]. The disease is also heterogeneous. Some patients experience brief, self-limited episodes, whereas others progress to persistent or permanent AF in the setting of atrial enlargement, fibrosis, electrical remodeling, inflammation, and impaired contractile function.

This progressive biology is captured by the concept of atrial myopathy. Atrial myopathy includes changes in atrial structure, conduction, calcium handling, autonomic innervation, and extracellular matrix organization that increase the likelihood that AF will initiate and persist. Once AF is established, the arrhythmia itself can accelerate electrical and structural remodeling, creating a self-reinforcing process commonly summarized as “AF begets AF” \[3,4\]. Fibrosis and fibroblast activation can interrupt conduction and promote re-entry, while calcium-handling abnormalities and autonomic activation can facilitate triggered activity and ectopic firing \[5-7\].

Current treatment is therefore necessary but incomplete. Anti-arrhythmic drugs and catheter ablation remain central to symptom control and rhythm management, but they do not eliminate every component of the underlying substrate. Pulmonary vein isolation may suppress important triggers, yet recurrence remains common when atrial fibrosis, obesity, hypertension, sleep apnea, alcohol exposure, inflammation, or autonomic remodeling remain active. Contemporary guidelines increasingly reflect this reality. The 2023 ACC/AHA/ACCP/HRS guideline emphasizes risk-factor management, sleep-disordered breathing assessment, weight management, exercise, and alcohol reduction as part of comprehensive AF care. The 2024 ESC guideline places comorbidity and risk-factor management at the beginning of the AF-CARE pathway, before stroke prevention, rate and rhythm control, and reassessment \[8,9\].

The clinical difficulty is that these interventions are often delivered without a molecular description of the substrate they are intended to modify. A patient may be told to improve sleep, lose weight, reduce alcohol intake, or treat sleep apnea, but current clinical practice rarely identifies which biological programs might make that patient particularly vulnerable to these exposures. Genetics has improved the prediction of AF susceptibility, but the movement from genetic risk to clinically interpretable molecular mechanisms remains incomplete.

### **1.2 Why a PTSD-proximal library is a fair clinical question**

Post-traumatic stress disorder provides a clinically relevant context in which chronic stress, sleep disturbance, autonomic dysregulation, and cardiovascular disease intersect. In a prospective cohort of nearly one million young and middle-aged veterans, PTSD was associated with a higher incidence of early AF after adjustment for demographic factors, lifestyle factors, established cardiovascular risk factors, and depression. The adjusted hazard ratio was approximately 1.13 \[10\].

This association does not establish that PTSD directly causes AF. It does, however, raise a clinically important question: could chronic trauma-related exposures influence the expression of an inherited or pre-existing atrial substrate? The question is particularly relevant in younger veterans, in whom AF may occur before the accumulation of conventional age-related risk factors. Insomnia has also been associated with incident AF in younger veterans, with approximately 32% higher adjusted risk and AF onset up to two years earlier among those with insomnia \[11\]. Recent veteran research has further associated traumatic brain injury with subsequent AF or atrial flutter, although this evidence remains epidemiologic and does not identify a specific mechanism \[12\].

Several biological pathways could connect PTSD-related exposures to AF. Persistent sympathetic activation may alter atrial electrophysiology, calcium handling, and vascular tone. Reduced heart-rate variability may indicate impaired autonomic flexibility. Sleep fragmentation and obstructive sleep apnea can increase sympathetic activity, intermittent hypoxia, oxidative stress, inflammation, and blood-pressure variability. Alterations in hypothalamic–pituitary–adrenal signaling may affect immune and metabolic regulation. These mechanisms are not mutually exclusive and may operate together over time \[13-15\].

The epigenetic literature on PTSD provides a second reason to examine this interface. PTSD has been associated with altered DNA methylation in immune, glucocorticoid, stress-response, and neurobiological pathways \[16-18\]. The GSE76401 study examined whole-blood methylation in Operation Iraqi Freedom and Operation Enduring Freedom veterans and provided a source of PTSD-related genes and epigenetic pathways. The present work used that source to define a hypothesis-generating pathway library rather than to claim that the PTSD epigenetic signature had been independently reproduced.

The purpose of using a PTSD-proximal library was therefore clinical and mechanistic, not confirmatory. The analysis asked whether AF-associated genetically predicted expression would concentrate in pathways that had already been implicated in stress-related epigenetic research. A positive result would not demonstrate shared inherited architecture between PTSD and AF. It would instead identify biological neighborhoods in which an inherited AF substrate and stress-related exposures could plausibly converge.

### **1.3 Mechanistic priors that make PI3K–AKT and neurocardiac maps testable**

The first mechanistic prior was PI3K–AKT and its related RAS, MAPK, mTOR, and growth-factor signaling networks. PI3K–AKT signaling regulates cell survival, metabolism, growth, hypertrophy, mechanotransduction, and inflammatory responses \[19,20\]. In the heart, these functions are relevant to cardiomyocyte survival, vascular biology, fibroblast activation, and remodeling. PI3K-related signaling is also context-dependent. Both insufficient and excessive signaling may be harmful, depending on the isoform, tissue, disease state, and duration of perturbation.

This bidirectionality is important for interpreting the present findings. A PI3K–AKT enrichment signal is not equivalent to uniform pathway activation. It represents a coordinated pattern of genetically predicted expression associations across a gene set that includes positive and negative gene-level Z scores. The pathway may therefore identify a remodeling and growth–survival neighborhood without specifying whether a single pharmacologic intervention should increase or decrease pathway activity.

The second prior was a neurocardiac layer involving dopaminergic, cholinergic, circadian, neurotrophin, cyclic AMP, and calcium-related signaling. The heart possesses an intrinsic and extrinsic autonomic nervous system, and autonomic activation can influence atrial refractoriness, conduction, triggered activity, and AF initiation \[13,14\]. Circadian regulation influences cardiovascular autonomic control, metabolism, inflammation, and sleep. These observations are clinically relevant because sleep-disordered breathing, insomnia, shift work, and nocturnal autonomic changes are already recognized as potential modifiers of AF risk \[21,15\].

The third prior was neurotrophin biology. BDNF is best known for its role in neuronal development, synaptic plasticity, learning, and memory, but neurotrophins also have cardiovascular effects. They can influence endothelial cells, vascular smooth muscle cells, cardiomyocytes, angiogenesis, and neural regulation of the cardiovascular system \[22,23\]. BDNF is consequently a plausible candidate at the intersection of stress biology, neuroplasticity, vascular signaling, and cardiac autonomic regulation. Plausibility, however, is not evidence of mediation. The present analysis was designed to nominate BDNF for follow-up, not to establish it as a therapeutic target.

### **1.4 Aim and pre-specified claim boundary**

The aim of this study was to determine whether AF-associated genetically predicted expression was enriched within a KEGG pathway space derived from PTSD-epigenetic gene lists, to quantify the degree of pathway redundancy, to assess the internal stability of the leading signals, and to identify any gene-level intersection between curated PTSD-related panels and AF-associated pathways.

The claim boundary was specified in advance. Cross-pathway FDR and cluster-level FDR defined the primary discovery claims. The CORE/robustness matrix described internal stability and did not constitute replication. Bridge genes were interpreted as hypothesis-generating convergence candidates. The analysis did not establish causality, mediation, colocalisation, Mendelian randomization of BDNF, PTSD–AF shared genetic architecture, or treatment efficacy.

## **2\. Methods**

### **2.1 AF genetic instrument**

The AF source was the large multi-ancestry genome-wide association study \[24\], which included more than 180,000 AF cases and identified more than 350 AF-associated loci. The study provided a broad genetic basis for evaluating downstream gene-level and pathway-level associations.

The present analysis used S-PrediXcan summary results derived from that AF GWAS. Results were available for heart atrial appendage, left ventricle, and whole blood. Atrial appendage was selected because of its direct relationship to the atrial substrate. Left ventricle was included as a related myocardial tissue, whereas whole blood provided a circulating and immune-relevant comparison. These tissues were not treated as independent biological experiments. They were used to examine whether pathway-level patterns were present across cardiac and circulating prediction models.

### **2.2 TWAS models**

S-PrediXcan integrates GWAS summary statistics with expression-prediction models trained using genetic variants associated with gene expression. The output is a gene-level association between genetically predicted expression and the clinical trait of interest \[25,26\]. The analysis used tissue-specific prediction models based on GTEx resources and retained both the tissue-specific Z scores and a cross-tissue summary score.

For each gene, the cross-tissue meta-Z was calculated using Stouffer aggregation. In practical terms, the tissue-specific Z scores were summed and divided by the square root of the number of contributing tissues. A positive value indicated that genetically predicted expression was associated with AF in the positive direction of the analysis statistic; it did not indicate measured overexpression in patients with AF. Similarly, a negative value did not demonstrate measured repression.

The independence assumption underlying simple Stouffer aggregation is only approximate in this setting. The tissue models use the same GWAS signal, may share regulatory variants, and can be correlated across tissues. TWAS associations may also reflect linkage disequilibrium between causal variants for AF and variants that predict expression of a nearby gene \[27,28\]. Accordingly, the cross-tissue meta-Z was treated as a prioritisation score rather than as an independent genome-wide gene-level p-value. Multi-tissue integration can improve sensitivity, but it does not remove the need for locus-level colocalisation and functional validation \[28,36\].

### **2.3 PTSD-epigenetic pathway library**

The PTSD-proximal library originated from the GSE76401 whole-blood methylation study of veterans with and without PTSD \[16\]. The original study design included 48 PTSD and 51 control participants in the training set. In the present re-analysis, the phenotype was parsed from the series-matrix labels because a numeric CAPS field was not available in the GEO metadata. The analysis therefore used the PTSD-positive and PTSD-negative labels encoded in the series-matrix titles and characteristics.

The methylation re-analysis used quantile-normalized M-values and a limma-style empirical-Bayes moderated t statistic. It did not reproduce the original paper’s full cell-composition and age-adjustment strategy, and it did not collapse CpGs into CpG islands in the same manner. The resulting contrast was close to null at the stringent CORE tier, with a balanced hypermethylation pattern and no FDR-surviving CORE set. The present study therefore treated the resulting PTSD-related gene lists as hypothesis-generating rather than as a validated PTSD molecular signature.

The downstream PTSD-related pathway analysis used promoter/CGI discovery genes and an association set that combined promoter-by-literature genes, core-by-literature genes, and a curated literature panel. These sets were tested against official GOBP and KEGG memberships using enrichment analysis. KEGG terms that met the downstream enrichment criterion were retained as the AF testing space. Forty-one KEGG maps were ultimately tested in the AF TWAS analysis.

This construction creates a deliberate restriction of the hypothesis space. The AF analysis was not an unbiased screen of all possible gene sets. It tested AF within a library that had first been connected to PTSD-related epigenetic gene lists. This design is appropriate for a focused bridge analysis but requires conservative interpretation. Generic pathways, especially cancer, addiction, synaptic, and cell-cycle maps, may appear because they reuse common signaling genes. KEGG disease labels were therefore interpreted as annotations of gene membership, not as evidence that AF shared the corresponding disease mechanism \[29-31\].

### **2.4 Enrichment and error control**

For each pathway, the analysis recorded the number of genes recovered, the total pathway size, the coverage percentage, the Stouffer Z, the mean Z, the mean absolute Z, the median Z, the Wilcoxon signed-rank p-value, and a competitive permutation p-value. The permutation test repeatedly sampled genes from the relevant AF gene universe and compared the observed absolute pathway score with scores from random gene sets of the same size.

The analysis used 10,000 permutations and a nominal threshold of p \< 0.05. Pathways were considered reliable when at least 60% of their genes were recovered and at least five genes were present. The primary multiple-testing correction was cross-pathway Benjamini–Hochberg FDR applied to the permutation p-values across the tested pathway collection \[32\].

The original pipeline also produced a family-wise FDR file that pooled p-values from the two enrichment tests within each pathway. Because that correction did not pool the permutation p-values across all 41 pathways, it was not used as the principal genome-wide pathway-discovery control. The cross-pathway FDR was used instead. This distinction is important because within-pathway correction and across-pathway correction answer different questions.

### **2.5 Robustness suite**

The robustness analysis was performed after the initial pathway ranking and reused the cached gene-level AF TWAS results. Single-gene leave-one-out influence was assessed using a 20% threshold. A gene was considered influential when its removal changed the absolute pathway Stouffer score by more than 20% or reversed its sign. The analysis also recalculated pathway scores after removing all influential genes.

Tissue sensitivity was assessed by omitting each of the three tissues in turn. Alternative aggregation used mean, median, cardiac-only, and blood-only pathway scores. Gene-level bootstrap analysis used 1,000 resamples per pathway and tissue, with each resample drawing approximately 80% of the available genes with replacement. Rank stability used 2,000 gene-resampling iterations.

Pathway redundancy was quantified using Jaccard similarity. A distance threshold of 0.65 was used for hierarchical clustering, corresponding to merging pathways with sufficiently similar gene membership. One representative pathway from each cluster was then carried forward for cluster-level FDR correction. These procedures were intended to distinguish a broad, repeated signaling backbone from genuinely independent pathway-level signals \[33,34\].

Stage 4 was explicitly treated as an internal sensitivity analysis. It resampled the same cached TWAS Z scores and did not generate an independent replication cohort. Bootstrap stability therefore indicates that a fixed signal is not easily disrupted by gene resampling; it does not establish out-of-sample validity.

### **2.6 Bridge definition**

The PTSD–AF bridge analysis examined overlap between a 35-gene PTSD-literature panel, a seven-gene promoter-by-literature panel, the AF-wide gene universe, the prioritised AF pathway universe, and the PI3K–AKT gene set. Candidate genes were evaluated according to pathway recurrence, magnitude of AF Z scores, cross-tissue sign consistency, panel membership, and survival after removal of other influential genes.

A recurrence-matched permutation test compared PTSD-literature genes with background AF genes matched on pathway recurrence. No colocalisation or Mendelian randomization of BDNF was performed. Those analyses were reserved for future work \[35,36\].

## **3\. Results**

### **3.1 Discovery layer**

The analysis tested 41 KEGG pathway maps within the PTSD-proximal library. PI3K–AKT signaling was the only pathway to survive cross-pathway FDR correction. Its Stouffer Z was 7.222, with a bootstrap 95% confidence interval from 2.89 to 11.62. The competitive permutation p-value was 0.0012, the cross-pathway FDR was 0.0492, and the Wilcoxon p-value was 0.007725. The pathway contained 262 recovered genes out of 354, corresponding to 74.0% coverage (Table 1).

**Table 1\. Pathway-level AF enrichment results in the discovery layer**

| Pathway | Stouffer Z | Permutation p | Cross-pathway FDR | Coverage | Recovered genes | Interpretation |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| PI3K–AKT signaling | 7.222 | 0.0012 | 0.0492 | 74.0% | 262/354 | Primary pathway-level discovery |
| Dopaminergic synapse | 6.946 | 0.0027 | 0.05535 | 75.8% | 100 | Suggestive; later cluster-level survivor |
| GnRH secretion | 5.503 | 0.0153 | 0.1389 | 75.0% | 48 | Suggestive; influence-sensitive |
| Circadian entrainment | 5.405 | 0.0178 | 0.1389 | 70.1% | 68 | Suggestive; partly hub-dependent |
| Neurotrophin signaling | 5.395 | 0.0155 | 0.1389 | 88.2% | 105 | Suggestive; internally stable |
| RAS signaling | 4.896 | 0.0267 | 0.1389 | 76.7% | 178 | Suggestive; internally stable |
| Alcoholism | 4.907 | 0.0271 | 0.1389 | 43.5% | 81 | Low-reliability because coverage was below 60% |

Twenty-four additional pathways were nominally suggestive by permutation p-value or absolute Stouffer Z. These included dopaminergic synapse, GnRH secretion, neurotrophin signaling, circadian entrainment, amphetamine addiction, RAS signaling, and alcoholism. Alcoholism had 81 recovered genes but only 43.5% coverage and was therefore flagged as low-reliability. The remaining secondary pathways were not treated as independent FDR-significant discoveries.

The original within-run family-wise FDR file contained 13 significant entries, including PI3K–AKT and dopaminergic synapse permutation tests, as well as Wilcoxon results for PI3K–AKT, dopaminergic synapse, RAS, GnRH secretion, neurotrophin signaling, circadian entrainment, cholinergic synapse, and relaxin signaling. These results were used as supportive information only. The principal discovery claim remained the single pathway-level cross-pathway FDR survivor, PI3K–AKT.

### **3.2 Redundancy layer**

The 25 pathway annotations carried forward into Stage 4 collapsed into approximately 22 Jaccard-defined redundancy clusters. This reduction was important because many of the nominally enriched pathways reused the same signaling genes. The highest pathway overlap occurred between breast cancer and gastric cancer, with a Jaccard similarity of 0.617 and 113 shared genes. Other notable overlaps included amphetamine addiction with cocaine addiction, dopaminergic synapse with circadian entrainment, dopaminergic synapse with amphetamine addiction, and RAS with RAP1 signaling.

After selecting one representative from each redundancy cluster, two cluster representatives survived cluster-level FDR correction. PI3K–AKT remained significant with a cluster FDR of 0.0264, and dopaminergic synapse reached a cluster FDR of 0.0297. Neurotrophin signaling, RAS signaling, amphetamine addiction, alcoholism, and GnRH secretion formed the next statistical band, with cluster FDR values of approximately 0.085.

**Table 2\. Redundancy-adjusted pathway clusters and cluster-level FDR**

| Cluster | Representative pathway | Cluster-level Z | Permutation p | Cluster FDR | Redundancy context |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 4 | PI3K–AKT signaling | \+7.22 | 0.0012 | 0.0264 | Singleton cluster |
| 14 | Dopaminergic synapse | \+6.95 | 0.0027 | 0.0297 | Clustered with circadian entrainment |
| 3 | Neurotrophin signaling | \+5.40 | 0.0155 | 0.08516 | Singleton cluster |
| 1 | RAS signaling | \+4.90 | 0.0267 | 0.08516 | Overlaps RAP1 signaling |
| 12 | Amphetamine addiction | \+5.02 | 0.0266 | 0.08516 | Clustered with cocaine addiction |
| 13 | Alcoholism | \+4.91 | 0.0271 | 0.08516 | Singleton cluster |
| 21 | GnRH secretion | \+5.50 | 0.0153 | 0.08516 | Singleton cluster |
| 7 | Breast cancer | \+4.23 | 0.05869 | 0.1174 | Clustered with gastric cancer |
| 6 | Pathways in cancer | \+4.33 | 0.05029 | 0.1174 | Singleton cluster |
| 15 | Relaxin signaling | \+4.34 | 0.05439 | 0.1174 | Singleton cluster |
| 5 | Human papillomavirus infection | \+4.45 | 0.0494 | 0.1174 | Singleton cluster |

The highest-overlap pairs were breast cancer and gastric cancer, with J=0.617 and 113 shared genes; amphetamine addiction and cocaine addiction, with J=0.422 and 35 shared genes; dopaminergic synapse and circadian entrainment, with J=0.363 and 61 shared genes; and RAS and RAP1 signaling, with J=0.335 and 111 shared genes.

These results changed the interpretation of the pathway count. The analysis prioritised 25 pathway annotations, but they represented approximately 22 redundancy-adjusted clusters. Only two cluster representatives met the cluster-level FDR threshold. The independent signal count was therefore two, not 25 (Table 2).

### **3.3 Stability layer**

All 25 prioritised pathways retained their direction under leave-one-tissue-out analysis. PI3K–AKT remained positive after omission of each tissue, with a full tissue-aggregated score of approximately \+7.60. It was positive in all three tissues, with tissue-specific scores of \+5.39 in left ventricle, \+3.89 in atrial appendage, and \+3.55 in whole blood.

The cardiac weighting of several pathways was more pronounced than their whole-blood signal. Dopaminergic synapse showed atrial, left-ventricular, and whole-blood scores of \+5.68, \+4.18, and \+1.11, respectively. Circadian entrainment showed \+5.50 in atrial appendage, \+2.39 in left ventricle, and \+0.47 in whole blood. Cholinergic synapse was positive in left ventricle and atrial appendage but negative in whole blood, with scores of \+4.06, \+3.40, and −0.51. This pattern supports a cardiac-weighted interpretation rather than a uniformly systemic blood-based signal.

Gene-level bootstrap stability was highest for PI3K–AKT, which had a mean fraction-positive of 0.96 across tissues. RAS signaling and neurotrophin signaling each had a fraction-positive of 0.91, while dopaminergic synapse had a fraction-positive of 0.90. These values indicate that the direction of the pathway score was preserved in most gene-resampling iterations. They do not indicate that every gene in the pathway was consistently associated with AF.

Influence-adjusted analysis preserved the direction of 21 of 25 prioritised pathways after removal of 411 unique influential genes. PI3K–AKT decreased from a mean tissue score of \+4.39 to \+2.40 but remained positive. Dopaminergic synapse decreased from \+3.82 to \+1.62. Neurotrophin signaling decreased from \+3.11 to \+0.94, and RAS signaling decreased from \+2.77 to \+1.00. In contrast, pathways in cancer, breast cancer, and melanogenesis reversed direction after influence adjustment. These reversals, together with their high gene overlap with other maps, argued against interpreting them as independent AF mechanisms.

**Table 3\. Internal stability of the CORE/robust pathway group**

| Pathway | Full tissue-aggregated Z | Tissues with |Z|\>1.96 | Bootstrap fraction-positive | Influence-adjusted Z | Rank stability | Stage 4 classification |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| PI3K–AKT signaling | \+7.60 | 3/3, all positive | 0.96 | \+2.40 | Top-10 stable | CORE/robust |
| Dopaminergic synapse | \+6.62 | 2/3, all positive | 0.90 | \+1.62 | Top-5 stable | CORE/robust |
| GnRH secretion | \+5.07 | 1/3, all positive | 0.76 | \+0.31 | Top-5 stable | CORE/robust |
| Circadian entrainment | \+5.09 | 2/3, all positive | 0.81 | \+0.23 | Top-5 stable | CORE/robust |
| Neurotrophin signaling | \+5.39 | 2/3, all positive | 0.91 | \+0.94 | Variable | CORE/robust |
| RAS signaling | \+4.79 | 3/3, all positive | 0.91 | \+1.00 | Variable | CORE/robust |
| Cholinergic synapse | \+4.62 | 2/3; cardiac-positive, blood-negative | 0.78 | \+0.66 | Top-10 stable | CORE/robust |

The Stage 3 single-gene leave-one-out analysis identified PI3K–AKT, dopaminergic synapse, neurotrophin signaling, RAS signaling, RAP1 signaling, and human papillomavirus infection as robust, with no genes exceeding the influence threshold within those pathway-specific analyses. GnRH secretion was influenced by KCNJ5, ESR2, CGA, and RAF1. Circadian entrainment was influenced by KCNJ5 and GNB4. The composite Stage 4 matrix classified seven pathways as CORE/robust: PI3K–AKT, dopaminergic synapse, GnRH secretion, circadian entrainment, neurotrophin signaling, RAS signaling, and cholinergic synapse. This classification reflected internal stability across tissue, bootstrap, influence, and rank dimensions; it was not equivalent to FDR significance (Table 3).

### **3.4 Anatomy of the PI3K–AKT hit**

The PI3K–AKT pathway contained 262 recovered genes in the Stage 3 meta-Z table. Of these, 231 were shared with other prioritised pathways and 31 were relatively specific to PI3K–AKT within the selected library. The shared genes had a mean Stouffer score of approximately \+3.86, whereas the relatively specific genes had a mean of approximately \+2.23. Both partitions therefore contributed in the same direction (Table 4).

**Table 4\. PI3K–AKT signal partition, concentration, and leading contributors**

| Analysis component | Gene count or threshold | Mean Stouffer Z | Mean fraction-positive | Notes |
| :---- | :---- | :---- | :---- | :---- |
| Stage 3 meta-Z pathway total | 262 | — | — | 231 shared and 31 relatively PI3K-specific genes |
| Stage 4 tissue-complete total | ≈189 | \+4.39 | 0.56 | Tissue-complete subset |
| Stage 4 shared genes | ≈168 | \+3.86 | 0.56 | Shared with other prioritised pathways |
| Stage 4 pathway-specific genes | ≈21 | \+2.23 | 0.58 | Relatively specific to PI3K–AKT |
| 50% cumulative absolute Z | 49 genes | — | — | Signal concentration threshold |
| 80% cumulative absolute Z | 122 genes | — | — | Signal concentration threshold |
| 90% cumulative absolute Z | 161 genes | — | — | Signal concentration threshold |
| ERBB2 | — | \+14.47 | — | Shared |
| IL6R | — | \+13.53 | — | Shared |
| GNB4 | — | \+11.16 | — | Shared |
| MLST8 | — | \+8.57 | — | Relatively specific |
| RPS6KB2 | — | −8.31 | — | Shared |
| RAF1 | — | \+8.02 | — | Shared |
| CCND2 | — | \+7.68 | — | Shared |
| MAPK3 | — | −6.41 | — | Shared |

The signal was distributed rather than concentrated in a single small subset. Approximately 50% of the cumulative absolute Z signal was reached by 49 genes, 80% by 122 genes, and 90% by 161 genes. The leading contributors included ERBB2 at \+14.47, IL6R at \+13.53, GNB4 at \+11.16, MLST8 at \+8.57, RPS6KB2 at −8.31, RAF1 at \+8.02, CCND2 at \+7.68, MAPK3 at −6.41, ITGA9 at \+6.03, EFNA1 at \+5.67, FGFR2 at −5.36, and CDKN1A at \+5.34.

The same molecular backbone recurred across the pathway library. MAPK3 appeared in 21 prioritised pathway sets, RAF1 in 19, and PIK3R3, AKT2, MAP2K2, PIK3R2, and PIK3CD in 16 each. The Stage 4 tissue-level table used a somewhat smaller set of genes with complete tissue information, averaging approximately 189 genes, of which approximately 168 were shared and 21 were relatively specific. This difference reflects the distinction between the meta-Z gene table and the tissue-complete subset rather than a contradiction in the underlying signal.

Together, these results support a broad PI3K/MAPK/RTK/G-protein growth–survival and remodeling neighborhood. They do not support a PI3K-catalytic-subunit-only interpretation. They also do not show that the pathway is uniformly activated or suppressed. The mixed gene-level directions are consistent with a coordinated but biologically heterogeneous signaling architecture.

### **3.5 Neurocardiac and clock layer**

Dopaminergic synapse was the second cluster-level FDR-significant representative. Its pathway-level Stouffer Z was \+6.946, its permutation p-value was 0.0027, and its pathway-level FDR was 0.05535. The cluster-level FDR was 0.0297. The pathway had 100 recovered genes and 75.8% coverage. It remained directionally stable under tissue omission and had a bootstrap fraction-positive of 0.90. No single gene exceeded the Stage 3 influence threshold, and its maximum single-gene change was approximately 19.1%.

The tissue pattern suggested a cardiac-weighted signal. Dopaminergic synapse scores were \+5.68 in atrial appendage, \+4.18 in left ventricle, and \+1.11 in whole blood. The pathway should not be interpreted as evidence that AF is a primary dopaminergic disorder or that patients with AF have a striatal dopamine deficit. The KEGG map contains receptors, G proteins, cyclases, kinases, calcium-related components, and CREB-family transcription factors. Its most defensible interpretation is a neurocardiac and intracellular cAMP–kinase neighborhood.

Circadian entrainment was closely related to dopaminergic synapse by gene membership, with a Jaccard similarity of approximately 0.36 and 61 shared genes in the Stage 4 analysis. The circadian score was positive in all three tissues, but its magnitude was greatest in atrial appendage. It had moderate bootstrap stability and was partly dependent on KCNJ5 and GNB4. Circadian biology is therefore best presented as a supporting component of the neuroautonomic layer rather than as an independent discovery.

Cholinergic synapse provided the most direct autonomic annotation in the pathway library. Its cardiac scores were positive, whereas its whole-blood score was negative. This discordance is informative: it suggests that the signal may be more relevant to cardiac autonomic biology than to circulating expression. GnRH secretion was also positive and highly ranked, but its leading genes included KCNJ5, ESR2, CGA, and RAF1. The map is better described as a GnRH-annotated neuroendocrine and ion-channel neighborhood than as evidence for a reproductive-hormone mechanism of AF.

### **3.6 PTSD interface**

The 35-gene PTSD-literature panel overlapped with 11 genes in the AF-wide universe: ADCYAP1R1, BDNF, CLOCK, CNR1, COMT, CREB3, CRHR2, GRIN2A, NR3C1, OXTR, and PCLO. Eight of these appeared within the prioritised AF pathway universe. The seven-gene promoter-by-literature panel overlapped with four AF genes, including BDNF, CNR1, GRIN2A, and NR3C1. Within PI3K–AKT, the PTSD-literature panel overlapped with BDNF and CREB3, whereas the promoter-by-literature panel overlapped with BDNF alone.

The recurrence-matched competitive test did not support broad enrichment of PTSD-literature genes within the AF-associated gene universe. Eleven PTSD-literature genes were present among 1,608 AF genes, with 1,597 background genes. The observed difference in mean maximum absolute Z was −0.347 for PTSD genes relative to background, and the recurrence-matched permutation p-value was 0.499. Unmatched permutation tests were similarly null, with p-values close to 0.50. These results indicate that the PTSD panel as a whole was not stronger in AF after accounting for gene recurrence.

**Table 5\. PTSD-panel overlap and bridge-gene robustness**

| Panel or candidate | Size or status | AF-wide overlap | AF-prioritised overlap | PI3K–AKT overlap | AF evidence | Interpretation |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| PTSD-literature panel | 35 genes | 11 | 8 | 2: BDNF, CREB3 | Recurrence-matched Δmean max|Z|=−0.347; p=0.499 | No panel-wide enrichment |
| Promoter-by-literature panel | 7 genes | 4 | 3 | 1: BDNF | Descriptive overlap only | Candidate convergence panel |
| BDNF | Individual candidate | — | Up to 7 pathways | Yes | Stage 3 max|Z|=3.10; Stage 4 max|Z|=2.19; mean fraction-positive=1.00; 14 tissues with |Z|\>1.96 | Lead hypothesis-generating bridge |
| CREB3 | Individual candidate | — | Up to 14 pathways | Yes | Stage 3 max|Z|=2.32; Stage 4 max|Z|=1.35; mean fraction-positive=0.00; 0 tissues with |Z|\>1.96 | Exploratory and AF-weak |

BDNF was the leading individual convergence candidate. In Stage 3, its maximum AF meta-Z was approximately 3.10, it appeared in seven prioritised pathway contexts, and its sign consistency was 1.00. In Stage 4’s tissue-level stability table, the maximum absolute Z was more modest at approximately 2.19, but the mean bootstrap fraction-positive was 1.00 and the signal remained after removal of other influential genes. The difference between 3.10 and 2.19 reflects the use of different summary tables rather than a change in the underlying candidate classification.

CREB3 was recurrent across approximately 14 pathway contexts, but its AF evidence was weak. Its Stage 3 maximum meta-Z was approximately 2.32, whereas its Stage 4 tissue-level maximum was approximately 1.35. It had no tissue-level Z exceeding 1.96 and a mean fraction-positive of 0.00. Its recurrence likely reflected membership in several generic synapse, cyclic AMP, addiction, and stress-response maps. BDNF was therefore retained as the lead hypothesis-generating bridge candidate, while CREB3 was classified as exploratory (Table 5).

## **4\. Discussion**

### **4.1 What was actually found**

This study identified a distributed AF-associated expression architecture within a pathway space selected from PTSD-related epigenetic findings. The principal pathway-level discovery was PI3K–AKT signaling, which survived cross-pathway FDR correction. After accounting for gene-set redundancy, PI3K–AKT and dopaminergic synapse were the two cluster representatives that survived cluster-level FDR. Seven pathway maps met the internal CORE/robustness composite.

The results should not be described as 25 independent AF mechanisms. Twenty-five maps were prioritised, but they represented approximately 22 redundancy-adjusted clusters. Many shared the same RAS, MAPK, G-protein, calcium, CREB, WNT, and cell-cycle genes. The appropriate reporting unit is therefore the signaling module or redundancy cluster rather than the raw number of KEGG labels.

The PTSD analysis produced a similarly important negative result. The PTSD-literature panel was not enriched in AF after recurrence matching. The bridge was therefore not a panel-wide genetic program. It was a gene-level observation centered on BDNF, with CREB3 as a weaker annotation-recurrent candidate. This pattern is consistent with the broader caution that TWAS can prioritize multiple correlated genes and should not be interpreted as proof that every associated transcript is causal \[28\].

### **4.2 Mechanistic reading that a clinician can use**

**Chassis: remodeling and cellular stress**

The PI3K–AKT, RAS, RAP1, MAPK, IL6R, ERBB2, and related pathways provide a plausible molecular description of an AF remodeling chassis. These pathways regulate cell survival, growth, metabolism, inflammation, extracellular matrix signaling, and responses to mechanical or neurohumoral stress. Those processes overlap with the known biology of atrial fibrosis and atrial myopathy, in which fibroblast activation, extracellular matrix deposition, atrial dilation, conduction heterogeneity, and calcium-handling abnormalities interact to promote AF persistence \[5,37,7\].

The current result is strongest when framed as a growth–survival and remodeling module rather than as isolated PI3K activation. The shared partition carried more of the signal than the relatively PI3K-specific partition, and the same genes recurred in RAS, RAP1, cancer, synaptic, and neuroendocrine maps. This convergence suggests that AF-associated genetically predicted expression is concentrated in a network of interacting signaling pathways. It does not identify one pathway as the sole driver of atrial remodeling.

Recent experimental work strengthens the relevance of PI3K biology to atrial disease but also demonstrates why therapeutic direction cannot be inferred from pathway enrichment alone. Reduced cardiac PI3K p110-alpha activity has been associated with atrial dysfunction, fibrosis, arrhythmia susceptibility, atrial enlargement, thrombus formation, and dysregulated PI3K-related lipids in experimental and human AF-related contexts \[38\].

**Critical translational caution on PI3K drugs**

The PI3K result should not be used to justify systemic PI3K inhibition for AF. PI3K signaling has cardioprotective functions, and pharmacologic inhibition of PI3K-alpha can increase late sodium current, prolong action potentials, and produce triggered activity in experimental cardiomyocytes. PI3K-alpha inhibitors have also been associated with broader cardiovascular toxicity, including arrhythmia burden and ventricular dysfunction \[39\].

This is a central translational distinction. A pathway can be strongly associated with AF while remaining an inappropriate direct drug target. Oncology PI3K inhibitors, including alpelisib-class drugs, should not be proposed as AF treatments on the basis of these results. The present analysis identifies a molecular neighborhood associated with AF susceptibility. It does not determine whether future intervention should enhance, inhibit, redirect, or stabilize any component of that neighborhood.

**IL6R as the nearest druggable hypothesis**

IL6R was among the strongest contributors to the PI3K–AKT signal. This observation is clinically interesting because IL-6 signaling has also been implicated in AF through genetic and Mendelian randomization studies. A Mendelian randomization study \[40\] reported associations between genetically influenced soluble IL6R and cardiovascular outcomes, including AF, and found that tissue-level IL6R associations were directionally consistent with the inferred effects of IL-6 signaling. A later proteome-wide Mendelian randomization study similarly nominated IL6RA among potential AF-related protein targets \[40,41\].

The distinction between soluble IL6R, membrane-bound IL6R, tissue expression, and downstream IL-6 activity must be maintained. These exposures are related but not interchangeable. Tocilizumab and other IL-6 pathway therapies are established for inflammatory diseases, but the present study does not support off-label IL-6 blockade for AF. A more appropriate next step would be to test IL6R at the locus level using AF GWAS, atrial eQTL, colocalisation, and directionally explicit Mendelian randomization. Observational studies could then compare incident AF among patients receiving IL-6 pathway therapies with carefully selected active comparators.

**Tuner: autonomic and circadian regulation**

The dopaminergic, cholinergic, circadian, neurotrophin, cyclic AMP, and calcium-related pathways provide a second layer that may be described as a neurocardiac tuner. The autonomic nervous system can alter atrial electrophysiology and arrhythmogenesis through sympathetic and parasympathetic pathways, intrinsic cardiac ganglia, circulating catecholamines, and interactions with calcium handling \[13,14\]. This biology is clinically relevant to nocturnal AF, sleep-disordered breathing, insomnia, and autonomic changes during psychological stress.

The tissue pattern supports caution rather than overstatement. Dopaminergic synapse was strongly positive in atrial appendage and left ventricle but much weaker in blood. Circadian entrainment showed a similar cardiac emphasis. Cholinergic synapse was positive in both cardiac tissues but negative in whole blood. These results are compatible with cardiac autonomic biology, but they do not establish that AF originates in the central nervous system or that dopamine-based therapies should be used to treat AF.

The relationship between this layer and current AF care is potentially important. Sleep, weight, alcohol, exercise, and obstructive sleep apnea are already clinical targets in AF management. Sleep loss can alter autonomic control, inflammatory signaling, oxidative stress, and cardiometabolic regulation \[21,15\]. The present findings suggest that these interventions may influence a biological neighborhood that overlaps with the AF-associated TWAS signal. This is a rationale for clinical stratification and mechanistic trials, not proof that the interventions act through the specific genes identified here.

**Gate: PTSD and BDNF**

The PTSD results support a gate model rather than a shared-genome model. A polygenic AF substrate may shape atrial structure and signaling, while trauma-related exposures influence when or how that substrate becomes clinically expressed. Potential gates include insomnia, obstructive sleep apnea, sympathetic activation, HPA-axis changes, inflammation, alcohol exposure, and metabolic stress.

BDNF is biologically plausible within this framework. It is involved in neuronal plasticity, learning, memory, and neuropsychiatric disease, while neurotrophin signaling also influences endothelial cells, vascular smooth muscle cells, cardiomyocytes, and cardiovascular innervation \[22,23,42\]. PTSD research has also emphasized the role of stress-related neuroplasticity and individual differences in recovery after trauma \[17,18\].

The present data do not show that PTSD-related methylation of BDNF is the AF-relevant molecular event. They do not show that BDNF mediates PTSD-associated AF risk, and they do not show that altering BDNF would prevent AF. BDNF should therefore be described as a lead hypothesis-generating convergence candidate. The modest AF Z score, its recurrence across several pathways, and its directionally consistent behavior justify validation, not clinical implementation.

### **4.3 How this tackles present difficulties: four concrete translations**

**Difficulty 1: AF recurrence after technically successful ablation**

Ablation can suppress important electrical triggers, but recurrence may reflect persistent atrial fibrosis, autonomic remodeling, inflammation, obesity, hypertension, alcohol exposure, or sleep-disordered breathing. The present analysis does not provide a new ablation score. It provides a molecular rationale for testing whether inherited AF susceptibility and chronic stress-related exposures identify patients who benefit most from intensive substrate modification.

A clinically relevant next study would enroll patients before ablation and measure polygenic AF risk, PTSD symptoms, insomnia, obstructive sleep apnea, body weight, alcohol exposure, blood pressure, heart-rate variability, and AF burden. The intervention would not be a new molecular drug. It would be a structured, trauma-informed risk-factor program with intensive sleep assessment, treatment of sleep apnea, exercise support, weight management, alcohol reduction, and coordinated psychiatric care. The primary outcome would be AF burden and recurrence, while pathway-related biomarkers would be secondary outcomes.

This approach is consistent with the direction of contemporary AF guidelines, which increasingly treat comorbidity management as part of rhythm-control care rather than as an optional add-on \[8,9\]. The molecular contribution of the present study is to suggest that such interventions may be acting on a remodeling and neuroautonomic substrate that is already visible in genetically predicted expression.

**Difficulty 2: Risk-factor management is clinically useful but biologically generic**

Weight reduction, alcohol reduction, exercise, and sleep treatment can improve AF outcomes, but they are not usually selected according to molecular subtype. The seven CORE/robust pathways could be used as a research stratification axis. They should not yet be used to direct patient treatment.

A prospective AF risk-factor clinic could measure AF burden, sleep duration, apnea severity, PTSD symptom burden, heart-rate variability, blood pressure, body weight, IL-6/IL6R-related biomarkers, and standardized BDNF measurements. The study could test whether patients with stronger cardiac-weighted pathway signatures show larger reductions in AF burden after sleep or autonomic interventions. It could also test whether PTSD modifies the relationship between these interventions and AF outcomes.

Such a design would address a practical limitation of current risk-factor care: the intervention is often sensible, but the patients most likely to benefit are not well defined. A module-based stratification approach could connect inherited risk, modifiable exposure, and treatment response without claiming that the module is itself a clinical diagnosis.

**Difficulty 3: PTSD cardiology has epidemiology without a clinical molecular handle**

The veteran cohort study \[10\] demonstrated that PTSD was associated with early incident AF after adjustment for conventional risk factors and depression. The insomnia findings reported in a subsequent study \[11\] further suggest that sleep disturbance may be relevant to AF prevention in younger veterans. These studies provide a clinical signal, but they do not specify how PTSD services should alter cardiovascular care.

The conservative translation is improved AF case-finding. PTSD clinics, veteran health services, and primary-care practices could consider opportunistic pulse assessment, symptom review, wearable rhythm monitoring, or low-threshold ECG evaluation in patients with PTSD who also have insomnia, obstructive sleep apnea, unexplained tachycardia, palpitations, or traumatic brain injury. This would be justified by the epidemiology and by the cardiac-weighted TWAS signal, not by BDNF.

BDNF measurement should not yet be added to routine PTSD laboratory testing. The present evidence does not establish assay standardization, clinical thresholds, predictive value, or treatment responsiveness. BDNF belongs in prospective validation studies, where it can be evaluated alongside AF burden, sleep, autonomic measures, inflammatory markers, and PTSD symptom trajectories.

**Difficulty 4: Drug development for atrial myopathy is limited**

The most immediate translational opportunity is not a new pathway inhibitor. It is a clinical trial that combines AF rhythm management with structured treatment of sleep, autonomic, metabolic, and trauma-related risk factors. This approach has a favorable safety profile, is compatible with current AF guidelines, and directly addresses the exposures most likely to function as clinical gates.

The IL-6/IL6R axis is a more distant pharmacologic hypothesis. It is attractive because it has genetic support and existing drug classes, but directionality, tissue specificity, infection risk, and arrhythmia safety require careful evaluation. Observational comparisons of tocilizumab with other biologics in inflammatory disease could provide an initial safety and hypothesis-testing framework.

BDNF is best considered a potential biomarker or stratification variable. It is not ready as a treatment target. A small uncontrolled study of low-dose BDNF in 22 patients reported reduced AF burden, but the design did not include randomization, a control group, or molecular validation. It cannot establish efficacy or mechanism and should not be used to support clinical BDNF treatment \[43\].

PI3K–AKT is the strongest pathway-level signal but the least straightforward direct drug target. Cardiac PI3K-alpha may be protective, and inhibition may be arrhythmogenic. Therefore, the present findings support biomarker development, target-direction studies, and tissue-specific experiments rather than systemic PI3K inhibition. Cancer- and addiction-labelled pathway drugs should not be proposed for AF because those labels mainly reflect shared gene membership rather than AF-specific biology.

### **4.4 What must not be claimed**

The analysis does not demonstrate that PI3K–AKT causes AF. It does not show that dopaminergic dysfunction causes AF or that AF is a primary dopamine disorder. It does not establish a central nervous system origin of AF. It does not demonstrate that PTSD and AF share a common inherited molecular architecture.

The analysis also does not establish that PTSD-related methylation of BDNF mediates AF risk, that BDNF is a clinically validated AF biomarker, or that BDNF treatment reduces AF. BDNF was identified as a candidate convergence gene, not as “the PTSD–AF bridge gene.” CREB3 was recurrent in the pathway library but lacked a corresponding tissue-level AF signal and should not be presented as a co-equal bridge candidate.

The Stage 4 results do not constitute independent replication. They resampled the same gene-level TWAS scores. The GSE76401-derived library was hypothesis-generating and not a fully corrected or independently replicated PTSD molecular signature. Cancer, addiction, HPV, and GnRH labels should be interpreted as pathway annotations, not as evidence of AF–cancer, AF–substance-use, viral, or reproductive-endocrine mechanisms.

### **4.5 Required next experiments**

The first requirement is independent AF replication. The pathway analysis should be repeated using an independent AF GWAS, ideally in a cohort with different recruitment and ancestry composition. The same 41-map library and the same cross-pathway FDR procedure should be prespecified before analysis.

The second requirement is locus-level resolution. AF GWAS and atrial eQTL data should be tested for colocalisation at IL6R, ERBB2, BDNF, KCNJ5, and other leading contributors. Colocalisation would determine whether the AF and expression associations are compatible with a shared causal variant, although it would not by itself prove mediation \[35\]. Fine-mapping and three-way analyses incorporating GWAS, eQTL, and TWAS data could help distinguish causal candidates from correlated neighboring transcripts \[28,36\].

The third requirement is PTSD-side molecular replication. BDNF should be examined using PTSD TWAS, PTSD methylation quantitative-trait-locus data, expression data, and, where possible, cell-type-specific and longitudinal samples. A useful design would test whether PTSD symptoms, insomnia, or treatment response are associated with BDNF methylation, predicted expression, protein concentration, or tissue-specific effects.

The fourth requirement is a prospective interaction study. Veterans or other trauma-exposed patients could be followed with baseline AF polygenic risk, PTSD severity, insomnia, sleep apnea, heart-rate variability, inflammatory markers, BDNF, and wearable rhythm monitoring. The primary hypothesis should be an interaction between inherited AF susceptibility and stress-related exposure, not simply a main effect of a single biomarker.

The fifth requirement is pharmacologic safety evaluation. IL-6 pathway therapy could be studied first through target-trial emulation in patients treated for approved inflammatory indications, comparing tocilizumab with active biologic comparators and examining incident AF, AF burden, ventricular function, infection, and cardiovascular hospitalization. This would be more informative than immediately proposing an AF trial without a safety signal.

Finally, intervention studies should test whether PTSD-informed sleep and risk-factor management reduces AF burden after ablation. BDNF and IL-6-related measures could be exploratory moderators. The most clinically credible trial is therefore one that improves detection and treatment of modifiable exposures while using the molecular module to explain heterogeneity in response.

### **4.6 Limitations**

This analysis has several limitations. First, it was a single-trait AF analysis. Because only AF was present in the pipeline, differential tests, profile proximity, pairwise disease statistics, and concordance analyses were not applicable. The absence of these analyses should not be interpreted as evidence against or in favor of similarity between PTSD and AF.

Second, only three tissues were available. Atrial appendage is clinically relevant but may not capture all atrial cell states, disease stages, or autonomic structures. Left ventricle is a related myocardial tissue but is not atrial tissue. Whole blood is useful for immune and circulating context but is not a substitute for atrial tissue. Tissue-specific TWAS results may also differ according to prediction-model quality and sample size.

Third, the cross-tissue Stouffer score assumes approximate independence, whereas TWAS models share GWAS variants and may be correlated across tissues and genes. The pathway analysis treats genes as aggregation units, but gene–gene correlation, linkage disequilibrium, shared eQTLs, and overlapping pathway membership may affect the effective number of tests. The Z scores should therefore be viewed as prioritisation scores rather than independent gene-level evidence.

Fourth, the pathway library was selected from a PTSD-proximal analysis. That restriction was central to the clinical question but may favor pathways with generic stress, immune, synaptic, or signaling annotations. The library was not independent of the PTSD hypothesis. Cancer- and addiction-labelled pathways were especially vulnerable to generic gene reuse, and several changed direction after influence adjustment.

Fifth, the PTSD-side source was limited. The GSE76401-derived re-analysis did not reproduce the full cell-composition and age correction or the original CpG-island collapsing strategy. Its CORE tier was near null. The 35-gene literature panel was curated and capped, and the seven-gene promoter-by-literature panel was small. The recurrence-matched null was appropriately conservative but had limited power because only 11 PTSD-literature genes were represented in the AF-wide universe.

Sixth, several gene-level Z scores were extreme. Examples included NACA, CFL2, ERBB2, KCNJ5, and GNB4. Although leave-one-out and influence-adjusted analyses reduced concern for PI3K–AKT and dopaminergic synapse, other pathway labels were sensitive to a small number of hubs. The 20% influence threshold was prespecified but remains operational rather than biologically validated.

Finally, no experimental validation was performed. The study did not measure expression, protein concentrations, phosphorylation, fibrosis, autonomic activity, or AF burden in the same individuals. It did not perform colocalisation, Mendelian randomization of BDNF, mediation analysis, or prospective clinical prediction. Independent cohorts and tissue-specific functional studies are required before any change to clinical practice.

## **5\. Conclusion**

This pathway-restricted AF TWAS analysis identified a distributed molecular architecture centered on a PI3K–AKT/RAS growth–survival and remodeling chassis, with a second error-controlled cluster in dopaminergic synapse and graded support from neurotrophin, circadian, cholinergic, and neuroendocrine signaling. The correct statistical summary is one pathway-level cross-pathway FDR survivor, two cluster-level FDR survivors, and seven pathways meeting the internal CORE/robustness composite. The result is not 25 independent mechanisms.

The PTSD interface was more limited. The recurrence-matched PTSD panel was null, and the data did not support a broad shared PTSD–AF genetic program. BDNF was the leading individual convergence candidate because it was recurrent across AF-prioritised maps, directionally consistent, and stable after removal of other influential genes. CREB3 was recurrent but AF-weak and should remain exploratory.

The most clinically useful interpretation is an environment-gated model. Inherited AF susceptibility may establish a remodeling-prone cardiac chassis, while chronic stress, insomnia, sleep apnea, autonomic dysregulation, inflammation, and related exposures may influence when that substrate becomes clinically expressed. This model provides a shared biological language for AF and PTSD services without claiming that they share a common genome.

The immediate translational opportunity is therefore better risk-factor and sleep care, more deliberate AF case-finding in high-risk PTSD populations, and prospective biomarker-guided trials. IL6R is a reasonable pharmacologic hypothesis for follow-up, BDNF is a validation candidate, and PI3K inhibition should not be proposed for AF on the basis of this study. Confirmation requires replication in an independent AF cohort, atrial eQTL colocalisation, PTSD-side molecular validation, and prospective testing of interactions between inherited AF risk and stress-related exposures. Until those studies are completed, the module is a map for clinical trials rather than a change to guideline-based treatment.

## **References**

1. Benjamin EJ, Levy D, Vaziri SM, D’Agostino RB, Belanger AJ, Wolf PA. Independent risk factors for atrial fibrillation in a population-based cohort: the Framingham Heart Study. *JAMA*. 1994;271(11):840-844. doi:10.1001/jama.1994.03510350050036

2. Chugh SS, Havmoeller R, Narayanan K, et al. Worldwide epidemiology of atrial fibrillation: a Global Burden of Disease 2010 study. *Circulation*. 2014;129(8):837-847. doi:10.1161/CIRCULATIONAHA.113.005119

3. Nattel S, Burstein B, Dobrev D. Atrial remodeling and atrial fibrillation: mechanisms and implications. *Circ Arrhythm Electrophysiol*. 2008;1(1):62-73. doi:10.1161/CIRCEP.107.754564

4. Nattel S, Harada M. Atrial remodeling and atrial fibrillation: recent advances and translational perspectives. *J Am Coll Cardiol*. 2014;63(22):2335-2345. doi:10.1016/j.jacc.2014.02.555

5. Dzeshka MS, Lip GYH, Snezhitskiy V, Shantsila E. Cardiac fibrosis in patients with atrial fibrillation: mechanisms and clinical implications. *J Am Coll Cardiol*. 2015;66(8):943-959. doi:10.1016/j.jacc.2015.06.1313

6. Heijman J, Voigt N, Nattel S, Dobrev D. Cellular and molecular electrophysiology of atrial fibrillation initiation, maintenance, and progression. *Circ Res*. 2014;114(9):1483-1499. doi:10.1161/CIRCRESAHA.114.302226

7. Travers JG, Kamal FA, Robbins J, Yutzey KE, Blaxall BC. Cardiac fibrosis: the fibroblast awakens. *Circ Res*. 2016;118(6):1021-1040. doi:10.1161/CIRCRESAHA.115.306565

8. Joglar JA, Chung MK, Armbruster AL, et al. 2023 ACC/AHA/ACCP/HRS guideline for the diagnosis and management of atrial fibrillation. *J Am Coll Cardiol*. 2024;83(1):109-279. doi:10.1016/j.jacc.2023.08.017

9. Van Gelder IC, Rienstra M, Bunting KV, et al. 2024 ESC guidelines for the management of atrial fibrillation developed in collaboration with the European Association for Cardio-Thoracic Surgery. *Eur Heart J*. 2024;45:3314-3414. doi:10.1093/eurheartj/ehae176

10. Rosman L, Lampert R, Ramsey CM, et al. Posttraumatic stress disorder and risk for early incident atrial fibrillation: a prospective cohort study of 1.1 million young adults. *J Am Heart Assoc*. 2019;8(19):e013741. doi:10.1161/JAHA.119.013741

11. Gaffey AE, Rosman L, Lampert R, et al. Insomnia and early incident atrial fibrillation: a 16-year cohort study of younger men and women veterans. *J Am Heart Assoc*. 2023;12(20):e030331. doi:10.1161/JAHA.123.030331

12. Stewart IJ, Howard JT, Amuan ME, et al. Traumatic brain injury is associated with the subsequent risk of atrial fibrillation or atrial flutter. *Heart Rhythm*. 2025;22(3):661-667. doi:10.1016/j.hrthm.2024.09.019

13. Chen PS, Chen LS, Fishbein MC, Lin SF, Nattel S. Role of the autonomic nervous system in atrial fibrillation: pathophysiology and therapy. *Circ Res*. 2014;114(9):1500-1515. doi:10.1161/CIRCRESAHA.114.303772

14. Shen MJ, Zipes DP. Role of the autonomic nervous system in modulating cardiac arrhythmias. *Circ Res*. 2014;114(6):1004-1021. doi:10.1161/CIRCRESAHA.113.302549

15. Tobaldini E, Costantino G, Solbiati M, et al. Sleep, sleep deprivation, autonomic nervous system and cardiovascular diseases. *Neurosci Biobehav Rev*. 2017;74(pt B):321-329. doi:10.1016/j.neubiorev.2016.07.004

16. Hammamieh R, Chakraborty N, Gautam A, et al. Whole-genome DNA methylation status associated with clinical PTSD measures of OIF/OEF veterans. *Transl Psychiatry*. 2017;7(7):e1169. doi:10.1038/tp.2017.129

17. Pitman RK, Rasmusson AM, Koenen KC, et al. Biological studies of post-traumatic stress disorder. *Nat Rev Neurosci*. 2012;13:769-787. doi:10.1038/nrn3339

18. Yehuda R, LeDoux J. Response variation following trauma: a translational neuroscience approach to understanding PTSD. *Neuron*. 2007;56(1):19-32. doi:10.1016/j.neuron.2007.09.006

19. Fruman DA, Chiu H, Hopkins BD, Bagrodia S, Cantley LC, Abraham RT. The PI3K pathway in human disease. *Cell*. 2017;170(4):605-635. doi:10.1016/j.cell.2017.07.029

20. Manning BD, Toker A. AKT/PKB signaling: navigating the network. *Cell*. 2017;169(3):381-405. doi:10.1016/j.cell.2017.04.001

21. Durgan DJ, Young ME. The cardiomyocyte circadian clock: emerging roles in health and disease. *Circ Res*. 2010;106(4):647-658. doi:10.1161/CIRCRESAHA.109.209957

22. Autry AE, Monteggia LM. Brain-derived neurotrophic factor and neuropsychiatric disorders. *Pharmacol Rev*. 2012;64(2):238-258. doi:10.1124/pr.111.005108

23. Caporali A, Emanueli C. Cardiovascular actions of neurotrophins. *Physiol Rev*. 2009;89(1):279-308. doi:10.1152/physrev.00007.2008

24. Roselli C, Surakka I, Olesen MS, et al. Meta-analysis of genome-wide associations and polygenic risk prediction for atrial fibrillation in more than 180,000 cases. *Nat Genet*. 2025;57:539-547. doi:10.1038/s41588-024-02072-3

25. Gamazon ER, Wheeler HE, Shah KP, et al. A gene-based association method for mapping traits using reference transcriptome data. *Nat Genet*. 2015;47(9):1091-1098. doi:10.1038/ng.3367

26. Gusev A, Ko A, Shi H, et al. Integrative approaches for large-scale transcriptome-wide association studies. *Nat Genet*. 2016;48:245-252. doi:10.1038/ng.3506

27. Barbeira AN, Dickinson SP, Bonazzola R, et al. Exploring the phenotypic consequences of tissue-specific gene expression variation inferred from GWAS summary statistics. *Nat Commun*. 2018;9:1825. doi:10.1038/s41467-018-03621-1

28. Wainberg M, Sinnott-Armstrong N, Mancuso N, et al. Opportunities and challenges for transcriptome-wide association studies. *Nat Genet*. 2019;51:592-599. doi:10.1038/s41588-019-0385-z

29. Kanehisa M, Furumichi M, Tanabe M, Sato Y, Morishima K. KEGG: new perspectives on genomes, pathways, diseases and drugs. *Nucleic Acids Res*. 2017;45(D1):D353-D361. doi:10.1093/nar/gkw1092

30. Subramanian A, Tamayo P, Mootha VK, et al. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. *Proc Natl Acad Sci U S A*. 2005;102(43):15545-15550. doi:10.1073/pnas.0506580102

31. Goeman JJ, Bühlmann P. Analyzing gene expression data in terms of gene sets: methodological issues. *Bioinformatics*. 2007;23(8):980-987. doi:10.1093/bioinformatics/btm051

32. Benjamini Y, Hochberg Y. Controlling the false discovery rate: a practical and powerful approach to multiple testing. *J R Stat Soc Series B Stat Methodol*. 1995;57(1):289-300. doi:10.1111/j.2517-6161.1995.tb02031.x

33. Efron B, Tibshirani RJ. *An Introduction to the Bootstrap*. Chapman & Hall; 1993\. No DOI assigned.

34. Jaccard P. Étude comparative de la distribution florale dans une portion des Alpes et du Jura. *Bull Soc Vaud Sci Nat*. 1901;37:547-579. doi:10.5169/seals-266450

35. Giambartolomei C, Vukcevic D, Schadt EE, et al. Bayesian test for colocalisation between pairs of genetic association studies using summary statistics. *PLoS Genet*. 2014;10(5):e1004383. doi:10.1371/journal.pgen.1004383

36. Zhu Z, Zhang F, Hu H, et al. Integration of summary data from GWAS and eQTL studies predicts complex trait gene targets. *Nat Genet*. 2016;48:481-487. doi:10.1038/ng.3538

37. Qin W, Cao L, Massey IY. Role of PI3K/Akt signaling pathway in cardiac fibrosis. *Mol Cell Biochem*. 2021;476:4045-4059. doi:10.1007/s11010-021-04219-w

38. Bass-Stringer S, Bernardo BC, Yildiz GS, et al. Reduced PI3K(p110α) induces atrial myopathy, and PI3K-related lipids are dysregulated in athletes with atrial fibrillation. *J Sport Health Sci*. 2025;14:101023. doi:10.1016/j.jshs.2025.101023

39. Sadasivan C, Zhabyeyev P, Labib D, White JA, Paterson DI, Oudit GY. Cardiovascular toxicity of PI3Kα inhibitors. *Clin Sci (Lond)*. 2020;134(19):2595-2622. doi:10.1042/CS20200302

40. Rosa M, Chignon A, Li Z, et al. A Mendelian randomization study of IL6 signaling in cardiovascular diseases, immune-related disorders and longevity. *NPJ Genom Med*. 2019;4:23. doi:10.1038/s41525-019-0097-4

41. Wang X, Huang T, Jia J. Proteome-wide Mendelian randomization analysis identified potential drug targets for atrial fibrillation. *J Am Heart Assoc*. 2023;12(16):e029003. doi:10.1161/JAHA.122.029003

42. Egan MF, Kojima M, Callicott JH, et al. The BDNF val66met polymorphism affects activity-dependent secretion of BDNF and human memory and hippocampal function. *Cell*. 2003;112(2):257-269. doi:10.1016/S0092-8674(03)00035-7

43. Fioranelli M, Spadafora L, Bernardi M, et al. Impact of low-dose brain-derived neurotrophic factor (BDNF) on atrial fibrillation recurrence. *Minerva Cardiol Angiol*. 2023;71(6):673-680. doi:10.23736/S2724-5683.23.06324-X

