# Guide to Analysis and Interpretation of Gene Lists

<p align="center">
  <i>Dr. Sina Beier</i>
</p>

## Table of contents
### Before you begin
1. [Introduction](#intro)
2. [Initial Quality Checks](#quality)

### Annotations and Structuring
3. [Annotation and Metadata Integration](#annotation)
4. [Prioritisation and Ranking](#ranking)

### Further Analyses
5. [Functional Enrichment Analysis](#enrichment)
6. [Network-Based Approaches](#network)
7. [Disease Gene Prioritisation](#disease)

### Integration
8. [Integration with Other Omics](#omics)

### Visualization and Reporting
9. [Visualization](#visualisation)
10. [Reporting and Reproducibility](#reporting)

### Final Considerations
11. [Common Mistakes and Best Practices](#caveat)
12. [Final Remarks](#final)
13. [References](#ref)


## 1. Introduction
<a id="intro"></a>

Gene lists are an ubiquitous output in bioinformatics analyses, usually comprised of genes of interest derived from experiments such as differential expression or regulation, genome-wide association studies (GWAS), variant annotation pipelines or representative markers of clustering in single cell and spatial transcriptomics. Proper analysis and interpretation of these gene lists are crucial for deriving meaningful biological insights. This guide provides a structured approach to further analyze gene lists, covering essential steps from initial quality checks to advanced analyses and reporting.

Information from this guide is not only applicable to gene lists but can also be adapted for other biological entities such as proteins, metabolites, or genomic regions.

<!---
Reminder how to add a figure:
<figure>
<p align="center"><img src="https://github.com/BioinfSina/GuidesAndDocs/blob/main/Pictures/expPlan.svg" alt="Alternative text"></p>
<figcaption><p align="center"><i>Figure caption</i></p></figcaption></figure>
--->

Why are gene lists so important and such common outputs in bioinformatics? Gene lists serve as a bridge between raw data and biological interpretation. They help researchers focus on specific genes that may play critical roles in the biological processes under study. However, gene lists can also be prone to misinterpretation if not analyzed carefully, leading to false conclusions or cherry-picking of results.
Taken out of context, gene lists can be misleading. Therefore, it is essential to approach their analysis systematically and critically.

This guide aims to provide a comprehensive overview of the steps involved in analyzing gene lists, highlighting best practices and common pitfalls to avoid. It should give you a solid foundation for conducting your own analyses and interpreting results in a biologically meaningful way when faced with gene lists in your research. We will cover various aspects, from [initial quality checks](#quality) to advanced analyses such as [functional enrichment](#enrichment) and [network-based approaches](#network). We will lead you through the process of [annotating your gene list](#annotation), [prioritizing genes](#ranking), integrating with other [omics data](#omics), [visualizing results](#visualisation), and [reporting](#reporting) the results while also ensuring reproducibility in your analyses.

## 2. Initial Quality Checks
<a id="quality"></a>

Quality checks are essential to ensure the reliability of your gene list before proceeding with further analyses. Even if the list originates from a reputable source or published dataset, errors and inconsistencies can propagate and compromise downstream results. Performing these checks early will save time and prevent misleading interpretations.

The first step is to validate the gene identifiers used in your list. Common identifiers include Ensembl IDs [[1]](#ensembl), gene symbols, or Entrez Gene IDs, but also many species-specific and specialty identifiers exist. Different tools ahd databases use different ID systems. Ensure that the identifiers are up-to-date and correspond to the correct species. Tools like `bioMart` [[2]](#biomart) or the `AnnotationHub` package [[3]](#annotationhub) in R or python tools like `mygene`[[4]](#mygene), [[5]](#mygenegit) combined with relevant databases can help with this task. Make sure your identifiers are consistent throughout the list, so no multiple ID types are mixed together. It's also important to use up-to-date annotations, as gene nomenclature and identifiers can change over time. Record the genome build and annotation version used for your gene list (e.g., GRCh38, Ensembl v109).

If identifiers are inconsistent or ambiguous, consider mapping them to a common format. Remove any duplicates or ambiguous IDs that may lead to confusion in downstream analyses. Commonly used formats are for example HGNC symbols for human genes, MGI IDs for mouse, Flybase gene IDs for fruit fly, etc.
Check for missing annotations or genes that lack sufficient information. This can be done by cross-referencing your gene list with comprehensive databases such as Ensembl [[1]](#ensembl), NCBI Gene, or UniProt[[6]](#uniprot). Missing annotations may indicate that certain genes are less studied or poorly characterized, which could impact the interpretation of results.
Additionally it can be necessary to remove duplicates and ambiguous IDs from your list. Duplicates can arise for example from different transcript variants being represented separately. Ambiguous IDs may include predicted transcripts or placeholder IDs (e.g., “LOC” genes) that lack clear functional annotations. To remove duplicates, consider collapsing entries by keeping the most significant metric (e.g., lowest p-value) or the most relevant transcript variant based on your research context. To identify ambiguous IDs, look for patterns in the naming conventions or cross-reference with authoritative databases to determine their validity and remove predicted or poorly characterized entries.

Some of your entries may not map to any known gene or may correspond to deprecated or obsolete identifiers. If they cannot be resolved by cross-referencing up-to date databases, these entries should be flagged for further investigation or removed from the list.

Finally, assess the size of your gene list. Extremely large or small lists may require different analytical approaches. For instance, very large lists may lead to challenges in processing time and memory needed, with some tools restricting the input size, while very small lists may lack sufficient data for meaningful interpretations, especially in enrichment analyses. A good rule of thumb is to have at least 20-30 genes for enrichment analyses to achieve statistical power. Working with thousands of genes may require specialized tools or strategies to handle the data effectively and may also indicate a need for further filtering or prioritization. Small lists of under 10 genes may not yield statistically significant results in enrichment analyses. Larger lists over 2000 genes may require filtering or the use of rank-based methods like GSEA.

Post-quality check, ensure that you documented all existing metadata associated with your gene list, so you can later also add more through further [annotation](#annotation). This includes any statistical measures (e.g., fold changes, p-values) and the context in which the genes were identified (e.g., experimental conditions, tissue types). Proper documentation will facilitate [reproducibility](#reporting) and interpretation of your analyses. Don't forget to include any manual curation steps taken during the quality check process in your documentation and store both raw and processed versions of your gene list for future reference.

### QC Checklist
✔ Are all gene IDs valid and species-correct?

✔ Are IDs mapped to a consistent format (e.g., gene symbols, database IDs from a relevant database)?

✔ Have duplicates and ambiguous entries been removed?

✔ Are missing annotations flagged or handled?

✔ Is the list size appropriate for downstream analysis?

✔ Have you documented annotation version and any manual curation steps?


Quality checks are essential to ensure the reliability of your gene list before proceeding with further analyses. Gene lists may contain errors or inconsistencies that can affect downstream analyses. Even if the gene list is derived from a reputable source or prominent publications or datasets, it is prudent to perform basic quality checks.


## 3. Annotation and Metadata Integration
<a id="annotation"></a>

Gene lists can come as simple lists of gene identifiers maybe being a subset of a larger list which has been filtered by any given parameter or they include additional metadata such as expression levels, p-values, fold changes, or other relevant metrics.  However, to derive meaningful biological insights, it is often crucial to enrich these lists with additional annotations and metadata.

Annotations provide biological context, enabling functional interpretation, pathway analysis, and prioritization. Missing or incorrect annotations can lead to biased or incomplete results.

First you need to identify relevant annotations for your genes. Common general annotations include gene names, descriptions, chromosomal locations, and featuretypes (e.g., protein-coding, non-coding RNA). Use databases like Ensembl [[1]](#ensembl), NCBI Gene, or UniProt [[6]](#uniprot) to retrieve these annotations. Basic functional annotations include Gene Ontology (GO) terms [[7]](#go) [[8]](go2023), pathway memberships (KEGG [[9]](#kegg), Reactome[[10]](#10)), and protein domains (Pfam[[11]](#pfam), InterPro[[12]](#interpro)). Some databases also include structural information or known interactions, which can be valuable for downstream analyses, as well as disease associations from resources like OMIM [[13]](#omim) or DisGeNET [[14]](#disgenet). If your gene list includes species other than human or mouse - especially for non-model organisms, ensure that the annotation databases you use cover the relevant organism. Additionally, consider ortholog mapping if you plan to compare results across species and also for future literature research to match relevant studies in model organisms.

These additional annotations can provide insights into the biological roles of the genes in your list, their involvement in pathways, and potential disease associations. They can be retrieved from various databases and resources, depending on the organism and the specific annotations needed. Commonly used databases include Ensembl, NCBI Gene, UniProt, KEGG, Reactome, and others mentioned above. Tools and packages in R (e.g., `biomaRt` [[2]](#biomart), `AnnotationHub`[[3]](#annotationhub)) or Python (e.g., `mygene`[[4]](#mygene), [[5]](#mygenegit)) can facilitate the retrieval of these annotations programmatically. You might remember these tools from the [quality check section](#quality) as they can also be used to map and validate gene IDs.

Integrate the retrieved annotations into your gene list, ensuring that each gene is associated with its corresponding metadata. 
This can be done by creating a structured table or data frame where each row represents a gene and columns represent different annotations and metrics. Ensure that the integration process maintains the integrity of the original data, avoiding mismatches or misalignments and that you handle potential multi-mapping appropriately.
Maintain a record of the annotation sources, versions, and dates used for retrieval. This information is crucial for reproducibility and future reference, as databases are frequently updated. Consider automating the annotation process using scripts or workflows to facilitate reproducibility and ease of updates in the future.


### Annotation Checklist
✔ Basic gene info retrieved?

✔ Functional annotations included (GO, pathways, domains)?

✔ Disease associations added if relevant?

✔ Species coverage and ortholog mapping handled?

✔ Annotation sources and versions documented?


## 4. Prioritisation and Ranking
<a id="ranking"></a>

Ranking genes based on specific criteria can help prioritise those which are most relevant to your research question. Depending on the context of your study, you may want to rank genes based on various factors such as expression levels, statistical significance, or biological relevance. 

Common ranking criteria include statistical significance (p-values, adjusted p-values), magnitude of change (fold change, effect size), and biological relevance (known involvement in pathways, diseases, or relevance to your hypothesis). You may also consider network features such as hub genes based on centrality measures or external evidence like disease associations (OMIM [[13]](#omim), DisGeNET[[14]](#disgenet)) or drug-target relevance (DrugBank[[15]](#drugbank)).

After defining your ranking criteria, apply ranking algorithms or scoring systems to your gene list. This can be done using custom scripts or existing tools that support gene prioritisation. Make sure to choose appropriate thresholds for significance and relevance based on your specific research context. Ranking can often be done by numerical sorting of relevant columns in your annotated gene list table, however sometimes more complex scoring systems that integrate multiple criteria may be beneficial.

For example you can rank genes with associated expression data by a combination of fold change and adjusted p-value and add network centrality measures from a protein-protein interaction network to prioritise genes that are not only significantly differentially expressed but also central in relevant biological networks.

Example scoring formula:

```
Composite Score = w1*(Normalized Fold Change) + w2*(Adjusted p-value rank) +
                  w3*(Network Centrality)
```

Where `w1`, `w2`, and `w3` are weights assigned to each criterion based on their importance in your study.

It can be helpful to use rank aggregation methods when multiple scoring systems are applied. Rank aggregation techniques like Borda count or Robust Rank Aggregation can help combine different rankings into a single consensus list.

There are also more advanced approaches for gene prioritisation, especially when dealing with large gene lists or complex datasets. Machine learning techniques like Random Forest or SVMs can be employed to predict gene relevance based on various features derived from your annotations and metadata if they have been trained on known genes relevant to your question. 
Graph-based algorithms can also be used to identify key genes within interaction networks.
Tools like `ToppGene`[[16]](#toppgene), `Endeavour` [[17]](#endeavour), or `DisGeNET` [[14]](#disgenet) scoring can facilitate advanced prioritisation based on integrated data sources and machine learning approaches.

After ranking, validate the prioritisation results by cross-referencing with known literature or experimental data. This can help confirm the biological relevance of the top-ranked genes and ensure that the prioritisation aligns with existing knowledge. To visualize the prioritisation results, consider creating ranked bar plots, scatter plots (effect size vs prioritization score), or highlighting top genes in network diagrams.

### Prioritisation Checklist

✔ Are ranking criteria clearly defined? 

✔ Have you combined statistical and biological evidence?

✔ Is the prioritization process reproducible?

✔ Are advanced methods considered for large lists or complex datasets?


## 5. Functional Enrichment Analysis
<a id="enrichment"></a>

Especially for longer gene lists, functional enrichment analysis can provide insights into the biological processes, molecular functions, and cellular components associated with your genes. Enrichment analysis helps identify overrepresented functions or pathways in your gene list compared to a background set, which can shed light on underlying biological themes. 

There are several types of enrichment analyses available, each with its own strengths and limitations . The most common approaches include Overrepresentation Analysis (ORA) and Gene Set Enrichment Analysis (GSEA). ORA tests whether certain terms (e.g., GO terms, pathways) occur more frequently in your gene list than expected by chance, while GSEA is a rank-based method that considers the entire list and is particularly useful for large lists or continuous data.
Other methods include single-sample GSEA (ssGSEA) for individual sample-level enrichment and [network-based enrichment approaches](#network) that incorporate interaction networks for context [[18]](#funenrichment).

When performing enrichment analysis, it is crucial to choose an appropriate background set of genes (also called the universe). The background can be the entire genome, all expressed genes in your dataset, or a specific subset relevant to your experiment. The choice of background can significantly impact the results of the enrichment analysis.

Enrichment analysis is usually based on specific databases and ontologies that provide functional annotations for genes. Commonly used databases include Gene Ontology (GO)[[7]](#go), [[8]](#go2023), KEGG [[9]](#kegg), Reactome [[10]](#reactome), WikiPathways [[19]](#wikipathways), Pfam [[11]](pfam), InterPro [[12]](#interpro), OMIM [[13]](#omim), DisGeNET [[14]](#disgenet), and Human Phenotype Ontology (HPO) [[20]](#hpo). The choice of database depends on the research question and the organism being studied.

There are different tools and databases available for functional enrichment analysis. Some popular options include the web services of `g:Profiler` [[21]](gprofiler), `DAVID`[[22]](#david), `Enrichr` [[23]](#enrichr); `clusterProfiler` [[24]](#clusterprofiler), `fgsea` [[25]](#fgsea) or `ReactomePA` [[26]](#reactomePA) packages in R or the python tools `goatools` [[27]](#goatools) and `gprofiler` [[28]](#pygprofiler). These tools often support multiple types of enrichment analyses, including Gene Ontology (GO) [[7]](#go), [[8]](#go2023) enrichment and pathway enrichment.

Another tool to consider for functional enrichment is `FunJaccR` [[29]](#funjacc), which provides a user-friendly interface for performing enrichment analyses and visualizations in R.

When performing enrichment analysis, it is essential to define an appropriate background set of genes (sometimes called the universe). This could be the entire genome, all expressed genes in your dataset, or a specific subset relevant to your study. The choice of background can significantly impact the results of the enrichment analysis.
It's also important to apply multiple testing correction methods (e.g., FDR, Bonferroni) to control for false positives when interpreting enrichment results. Many tools provide this by default, otherwise you may need to adapt the options or apply corrections manually.

Visualization of enrichment results can help interpret and communicate findings effectively. Common visualization methods include dot plots, bar plots, enrichment maps, and pathway diagrams.
Dot plots and bar plots can display the top enriched terms, while enrichment maps can provide a network-based visualization of relationships among enriched terms. Pathway diagrams can illustrate the context of enriched pathways. Many visualisations are available directly from enrichment tools or can be created using general plotting libraries in R (e.g., `ggplot2` [[30]](#ggplot2)) or Python (e.g., `matplotlib` [[31]](#matplotlib), seaborn [[32]](#seaborn)). Cytoscape [[33]](#cytoscape) can be used for network-based visualizations.



### Enrichment Checklist
✔ Is the background set (universe) appropriate?

✔ Are IDs mapped correctly for the chosen database?

✔ Was multiple testing correction applied?

✔ Are results interpreted in biological context (not just p-values)?


## 6. Network-Based Approaches
<a id="network"></a>

Apart from functional enrichment, network-based approaches can provide insights into the interactions and relationships among genes in your list. Constructing gene or protein interaction networks can help identify key regulators, hubs, or modules that may play critical roles in the biological processes of interest.

There are several types of networks that can be constructed based on your gene list, including protein-protein interaction (PPI) networks (e.g. STRING [[34]](#string), BioGRID [[35]](#biogrid), IntAct) [[36]](#intact), gene regulatory networks (RegNetwork [[37]](#regnet), TRRUST [[38]](#trrust)), co-expression networks (WGCNA [[39]](#wgcna)), and metabolic networks (KEGG [[9]](#kegg), Reactome [[10]](#reactome)). The choice of network type depends on the research question and the available data.

These networks are constructed using various data sources, including experimental interaction data, predicted interactions, co-expression patterns, and pathway information. Depending on your research question, you may want to focus on specific types of interactions, such as protein-protein interactions, gene regulatory networks, or metabolic networks or more general co-expression networks.
When constructing networks, it is essential to consider the confidence levels of the interactions included. Many databases provide confidence scores or evidence levels for interactions, which can help filter out low-confidence or predicted interactions. Setting appropriate thresholds for interaction confidence can improve the reliability of the constructed network.

After constructing the network, analyze the network to identify significant patterns or clusters as well as basic centrality measures (like degree and betweenness). This may involve identifying highly connected nodes (hubs), modules of co-expressed genes, or pathways enriched within the network. Tools like Cytoscape [[33]](#cytoscape) (with the MCODE [[40]](#mcode) module), Gephi [[41]](#gephi), or R packages like `igraph` [[42]](#igraph) and `ggraph` [[43]](#ggraph) can facilitate network analysis and visualization. 

After identifying hubs and modules, interpret their biological significance in the context of your research question. Hubs may represent key regulators or essential genes, while modules may correspond to specific biological processes or pathways. Additionally, you can integrate network analysis with functional annotation and enrichment results to provide a more comprehensive understanding of the biological context. If applicable, consider mapping disease genes or drug targets onto the network to identify potential therapeutic targets or biomarkers.

Cytoscape [[33]](#cytoscape) is a popular tool for visualizing and analyzing biological networks. It offers various plugins for functional enrichment visualization (e.g., ClueGO [[44]](#cluego)) and module detection (e.g., MCODE [[40]](#mcode)). When visualizing networks, consider highlighting hubs and key pathways to enhance interpretability.
Network visualization can aid in interpreting complex interactions and relationships among genes. Use visualization tools to create clear and informative network diagrams that highlight key features of your analysis.

Network-based approaches can provide insights into the interactions and relationships among genes in your list. Constructing gene or protein interaction networks can help identify key regulators, hubs, or modules that may play critical roles in the biological processes of interest. Networks can also be used to [prioritise](#ranking) genes based on their connectivity or centrality within the network as well as, connected with enrichment results, providing a more comprehensive understanding of the biological context.

### Network-based analysis Checklist
✔ Have you selected the appropriate network type (PPI, co-expression, regulatory)?

✔ Are confidence thresholds documented?

✔ Are hubs and modules identified and interpreted?

✔ Is the network integrated with functional enrichment?


## 7. Disease Gene Prioritisation
<a id="disease"></a>

If your research focuses on disease-related genes, consider prioritising genes based on their known associations with specific diseases or conditions. This can help identify potential biomarkers or therapeutic targets. Through disease gene prioritisation, you can focus your analyses on genes that are more likely to be relevant to the disease context of interest and thus enhance the translational potential of your findings.

Disease gene prioritisation involves ranking genes based on their relevance to a particular disease or set of diseases. This can be achieved by integrating various types of evidence, such as genetic associations (GWAS hits, ClinVar [[45]](#clinvar) pathogenic variants), functional annotations (GO [[7]](#go), [[8]](#go2023) terms linked to disease processes), literature mining, and clinical data (connection to known phenotypes, drug-target associations).

There are several databases and tools available for disease gene prioritisation, such as DisGeNET [[14]](#disgenet) for disease-gene associations, OMIM [[13]](#omim) for mendelian disorders and phenotypes, ToppGene [[16]](#toppgene) for functional similarity-based prioritisation, ClinVar [[45]](#clinvar) to determine clinicaly significant variants and Endeavour [[17]](#endeavour), which includes heterogeneous data sources and prioritisation options. 

Like for general gene prioritisation, define clear criteria for ranking disease genes. This may include the strength of genetic associations, functional relevance to disease mechanisms, and evidence from literature or clinical data. You may also consider integrating multiple sources of evidence into a composite score for ranking.
The results can then be integrated with expression data, network context, and functional annotations to provide a comprehensive view of the disease relevance of the genes in your list. Expression patterns in disease versus healthy tissues can provide additional insights into the potential roles of prioritized genes and can be found in databases like GTEx [[46]](#gtex) , the Human Protein Atlas [[47]](#humanproteinatlas) or disease-specific expression datasets.

### Disease Gene Prioritisation Checklist
✔ Are disease associations retrieved from multiple sources?

✔ Is evidence strength considered in ranking?

✔ Are results integrated with expression and network context?

✔ Is the prioritization process documented and reproducible?


## 8. Integration with Other Omics
<a id="omics"></a>

Integrating your gene list with other omics data (e.g., transcriptomics, proteomics, metabolomics, epigenomics) can provide a more comprehensive understanding of the biological context. Multi-omics integration can help identify key regulatory mechanisms and pathways that may not be apparent from one datatype alone. 
Integrating multiple omics layers can reveal complex interactions and regulatory networks that contribute to the biological processes of interest. This improves biomarker discovery and mechanistic insights.

There are several types of omics data that can be integrated with your gene list, including genomics (e.g., variants, CNVs), transcriptomics (e.g., RNA-seq, single-cell), proteomics (e.g., protein abundance), metabolomics (e.g., metabolic profiles), and epigenomics (e.g., DNA methylation, histone marks). The choice of omics data to integrate depends on the research question and the available datasets.

When integrating multiple omics datasets, it is essential to consider the compatibility of the data types. Different omics layers may have varying scales, distributions, and levels of noise. Preprocessing steps such as normalization, scaling, and batch effect correction may be necessary to ensure that the datasets are comparable.

For gene lists, the typical approach would be vertical integration, where different omics types are integrated for the same samples. However, horizontal integration (same omics type across different conditions or cohorts) can also be relevant depending on the context.

Adding additional omics layers can enhance the biological interpretation of your gene list. For example, integrating transcriptomic data can provide insights into gene expression patterns, while proteomic data can reveal post-translational modifications and protein abundance. Metabolomic data can shed light on metabolic pathways and fluxes associated with the genes in your list.

To be able to integrate additional omics data with your gene list you will have to map the omics data to the genes in your list. This may involve matching gene identifiers, genomic coordinates, or protein IDs depending on the omics type. Ensure that the mapping is accurate and consistent across datasets. You also need to ensure that the omics data is available for the same samples or conditions represented in your gene list. If not, consider using imputation methods or selecting a subset of samples with complete data across all omics layers. To match data appropriately, the datasets should be normalized and preprocessed  - including batch correction - to ensure comparability. Missing data should be handled appropriately, either through imputation or exclusion of samples with excessive missing values. Generally we only suggest imputation for few missing values, as it can create additional bias if overused.

There are several methods for multi-omics integration, including statistical approaches (e.g., correlation analysis, canonical correlation analysis), machine learning techniques (e.g., multi-view clustering, random forests), and network-based methods (e.g., multi-layer networks). Choose an integration method that aligns with your research question and the characteristics of your datasets. In R, there are packages like `mixOmics` [[48]](#mixomics), `MultiAssayExperiment` [[49]](#multiassay), and `MOFA2` [[50]](#mofa2) that facilitate multi-omics integration. In Python, tools like `MOFA+` [[51]](#mofaplus) and `scikit-multilearn` [[52]](#scikit) can be used for similar purposes.

### Integration Checklist
✔ Are all omics datasets normalized and batch-corrected?

✔ Is the integration method appropriate for your data types?

✔ Is the workflow documented and reproducible?


## 9. Visualization
<a id="visualisation"></a>

There are various visualization techniques that can help communicate the results of your gene list analysis effectively. Visualizations can aid in interpreting complex data and highlighting key findings. Some visualisations are specific to certain analyses, while others are more general-purpose.

For expression data, common visualizations include heatmaps, volcano plots, and MA plots. Heatmaps can display expression patterns across samples, while volcano plots highlight significant genes based on fold change and p-value. MA plots visualize log ratios versus mean expression.

<figure>
<p align="center"><img src="https://github.com/BioinfSina/GuidesAndDocs/blob/main/Pictures/GeneListPlotExamples.png" alt="Examples on plots to visualise gene expression and significant genes"></p>
<figcaption><p align="center"><i>Left: MA Plot, significant genes are blue; Center: Heatmap of top 20 differentially expressed genes for different conditions; Right: Volcano Plot showing significantly up and downregulated genes.</i></p></figcaption></figure>

Visualisation of enrichment results can be done using bar plots, dot plots, and enrichment maps. Bar plots and dot plots can display the top enriched GO terms or pathways, while enrichment maps can visualize relationships among enriched terms.

Network visualizations can be created using tools like Cytoscape or Gephi to illustrate interactions among genes. Consider using pathway diagrams to visualize enriched pathways and their components. 

Pathway visualizations can be created using tools like PathVisio or KEGG Mapper to illustrate the components and interactions within enriched pathways.

When creating visualizations, ensure that they are clear, informative, and appropriately labeled. Use color schemes that enhance readability and consider the target audience when designing visualizations. Avoid trying to include too much information in a single figure; instead, focus on key messages and use multiple figures if necessary. If you are dealing with restrictions on the number of graphs for a publication, prioritize those that best convey your main findings and try to add multiple panels within a single figure instead of including too much information in one panel.

Tools and libraries for visualization include R packages like `ggplot2` [[30]](#ggplot2) for general visualisations, `ComplexHeatmap` [[53]](#heatmap) for heatmaps, and `clusterProfiler` [[24]](#clusterprofiler) for enrichment visualizations. Python libraries such as `matplotlib` [[31]](#matplotlib), `seaborn` [[32]](#seaborn), and `plotly` [[54]](#plotly) can also be used for creating various plots. For network visualizations, Cytoscape [[33]](#cytoscape) and Gephi [[41]](#gephi) are popular choices. For pathway visualizations, KEGG Mapper [[55]](#keggmapper) and PathVisio [[56]](#pathvisio) are useful tools.

### Visualisation Checklist
✔ Is the visualization clear and readable?

✔ Are color schemes and labels consistent?

✔ Does the figure highlight key findings without clutter?

✔ Is the format suitable for publication or presentation?


## 10. Reporting and Reproducibility
<a id="reporting"></a>

Clear reporting ensures transparency and reproducibility, even if results are not published in a journal. Apart from publications, there are other ways to report your findings, such as preprints, conference presentations, or online platforms like GitHub (for code) or protocols.io for workflows.

In your reporting, include detailed descriptions of the methods used, including tool versions and parameters. Document any manual curation steps taken during the analysis. Clearly state the source of your gene lists and any filtering criteria applied.
Maintain detailed records of your analysis workflow, including data preprocessing steps, analysis methods, and results. This can be done using electronic lab notebooks (ELNs) or version control systems like GitHub [[57]](#github) to track changes in your analysis scripts and data.

When sharing code and data, consider hosting them on platforms like GitHub [[57]](#github) or Figshare [[58]](#figshare). Use workflow management systems like Snakemake [[59]](#snakemake) or Nextflow [[60]](#nextflow) to create reproducible analysis pipelines that can be easily shared and executed by others. For biological datasets, deposit raw data in public repositories such as GEO [[61]](#geo), ArrayExpress [[62]](#arrayexpress), or SRA [[63]](#sra), depending on the data type. Ensure that you include metadata to provide context for the datasets.

### Reproducibility Checklist
✔ Are methods and versions documented?

✔ Is code and data shared on a public platform?

✔ Are workflows reproducible and version-controlled?

✔ Is raw data deposited in an appropriate repository?


## 11. Common Mistakes and Best Practices
<a id="caveat"></a>

When analyzing gene lists, it is essential to be aware of common mistakes and best practices to ensure the validity and reliability of your results. 

Common mistakes include cherry-picking genes based on expected results, ignoring the importance of choosing the best the background set in enrichment analyses, overinterpreting single GO terms or pathways without considering the broader biological context, and failing to document methods and parameters used in the analysis.

Best practices include interpreting broader patterns and themes rather than focusing on isolated genes, validating findings experimentally or with independent datasets, applying multiple testing correction, and documenting all methods, versions, and parameters for reproducibility.


## 12. Final Remarks
<a id="final"></a>

Gene list analysis is a multifaceted process that requires careful consideration of various factors, from initial quality checks to advanced analyses and reporting. By following the structured approach outlined in this guide, researchers can derive meaningful biological insights from their gene lists while minimizing the risk of misinterpretation. The analysis of gene lists is not a one-size-fits-all process; it requires adaptation to the specific context of each study. Researchers should remain flexible and open to exploring different analytical approaches based on the characteristics of their gene lists and research questions. 
The process can even be cyclical, where initial findings lead to new hypotheses and further analyses. 

Therefore, it is essential to approach gene list analysis with a critical mindset and a willingness to iterate as needed. If you start a new analysis based on a gene list, use up-to-date databases and tools to ensure that your results reflect the latest knowledge in the field.

Collaboration with domain experts can provide valuable insights and help interpret results in a biologically meaningful way. Engaging with experts in the relevant biological area can enhance the quality and relevance of your analyses and help identify the best strategies for interpreting your gene list and to later validate findings experimentally.

## References
<a id="ref"></a>

<a id="ensembl">[1]</a>
Dyer SC et al. Ensembl 2025. Nucleic Acids Res. 2025;53(D1):D948–D957. doi:10.1093/nar/gkae1071

<a id="biomart">[2]</a>
Smedley D et al. BioMart – biological queries made easy. BMC Genomics. 2009;10:22. doi:10.1186/1471-2164-10-22

<a id="annotationhub">[3]</a>
Morgan M, Shepherd L. AnnotationHub: Client to access AnnotationHub resources. R package version 3.16.1. https://github.com/bioconductor/annotationhub

<a id="mygene">[4]</a>
MyGene.info: gene annotation as a service. https://mygene.info/

<a id="mygenegit">[5]</a>
Mygene python library GitHub repository. https://github.com/biothings/mygene.py

<a id="uniprot">[6]</a>
The UniProt Consortium. UniProt: the Universal Protein Knowledgebase in 2025. Nucleic Acids Res. 2025;53:D609–D617. doi:10.1093/nar/gkae1010

<a id="go">[7]</a>
Ashburner M et al. Gene Ontology: tool for the unification of biology. Nat Genet. 2000;25(1):25–29. doi:10.1038/75556

<a id="go2023">[8]</a>
The Gene Ontology Consortium. The Gene Ontology knowledgebase in 2023. Genetics. 2023;224(1):iyad031. doi:10.1093/genetics/iyad031

<a id="kegg">[9]</a>
Kanehisa M et al. KEGG: biological systems database as a model of the real world. Nucleic Acids Res. 2025;53:D672–D677. doi:10.1093/nar/gkae1025

<a id="reactome">[10]</a>
Milacic M et al. The Reactome Pathway Knowledgebase 2024. Nucleic Acids Res. 2024. doi:10.1093/nar/gkad1025

<a id="pfam">[11]</a>
Mistry J et al. Pfam: The protein families database in 2021. Nucleic Acids Res. 2021;49:D412–D419. doi:10.1093/nar/gkaa913

<a id="interpro">[12]</a>
Blum M et al. InterPro: the protein sequence classification resource in 2025. Nucleic Acids Res. 2024. doi:10.1093/nar/gkae1082

<a id="omim">[13]</a>
Amberger JS et al. OMIM.org: Online Mendelian Inheritance in Man (OMIM®). Nucleic Acids Res. 2015;43:D789–D798. doi:10.1093/nar/gku1205

<a id="disgenet">[14]</a>
Piñero J et al. DisGeNET: a comprehensive platform integrating information on human disease-associated genes and variants. Nucleic Acids Res. 2017;45:D833–D839. doi:10.1093/nar/gkw943

<a id="drugbank">[15]</a>
Knox C, Wilson M, Klinger CM, et al. DrugBank 6.0: the DrugBank Knowledgebase for 2024. Nucleic Acids Res. 2024 Jan 5;52(D1):D1265-D1275. doi: 10.1093/nar/gkad976

<a id="toppgene">[16]</a>
Chen J et al. ToppGene Suite for gene list enrichment analysis and candidate gene prioritization. Nucleic Acids Res. 2009;37:W305–W311. doi:10.1093/nar/gkp427

<a id="endeavour">[17]</a>
Tranchevent LC et al. Candidate gene prioritization with Endeavour. Nucleic Acids Res. 2016;44:W117–W121. doi:10.1093/nar/gkw365

<a id="funenrichment">[18]</a>
Reimand J et al. Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nat Protoc. 2019;14:482–517. doi:10.1038/s41596-018-0103-9

<a id="wikipathways">[19]</a>
Agrawal A et al. WikiPathways 2024: next generation pathway database, Nucleic Acids Research, Volume 52, Issue D1, 5 January 2024, Pages D679–D689, https://doi.org/10.1093/nar/gkad960

<a id="hpo">[20]</a>
Gargano MA et al. The Human Phenotype Ontology in 2024: phenotypes around the world. Nucleic Acids Res. 2024 Jan 5;52(D1):D1333-D1346. doi: 10.1093/nar/gkad1005. PMID: 37953324; PMCID: PMC10767975., https://doi.org/10.1093/nar/gkad1005

<a id="gprofiler">[21]</a>
Kolberg L et al. g:Profiler—interoperable web service for functional enrichment analysis and gene identifier mapping (2023 update) Nucleic Acids Research, May 2023; doi:10.1093/nar/gkad347

<a id="david">[22]</a>
Sherman BT et al. DAVID: a web server for functional annotation and functional enrichment analysis of gene lists (2025 update). Nucleic Acids Res. 2026 May 8:gkag470. doi: 10.1093/nar/gkag470.

<a id="enrichr">[23]</a>
Chen, EY et al. Enrichr: interactive and collaborative HTML5 gene list enrichment analysis tool. Bioinformatics 14, 128 (2013). https://doi.org/10.1186/1471-2105-14-128

<a id="clusterprofiler">[24]</a>
Yu G et al. clusterProfiler: an R package for comparing biological themes among gene clusters. OMICS: A Journal of Integrative Biology, 16(5), 284-287. doi:10.1089/omi.2011.0118.

<a id="fgsea">[25]</a>
Korotkevich G et al. “Fast gene set enrichment analysis.” bioRxiv 2019. doi:10.1101/060012, http://biorxiv.org/content/early/2016/06/20/060012.

<a id="reactomepa">[26]</a>
Yu G, He Q (2016). ReactomePA: an R/Bioconductor package for reactome pathway analysis and visualization. Molecular BioSystems, 12(12), 477-479. doi:10.1039/C5MB00663E. http://pubs.rsc.org/en/Content/ArticleLanding/2015/MB/C5MB00663E.

<a id="goatools">[27]</a>
Klopfenstein, DV et al. (2018). GOATOOLS: A Python library for Gene Ontology analyses. Scientific Reports, 8(1), 10872. doi.org.

<a id="pygprofiler">[28]</a>
Svensson V. python-gprofiler, https://github.com/vals/python-gprofiler

<a id="funjacc">[29]</a>
Reid A. FunjaccR. https://github.com/adamjamesreid/FunJaccR 

<a id="ggplot2">[30]</a>
Wickham H (2016). ggplot2: Elegant Graphics for Data Analysis. Springer-Verlag New York. ISBN 978-3-319-24277-4. https://ggplot2.tidyverse.org.

<a id="matplotlib">[31]</a>
Hunter JD. Matplotlib: A 2D Graphics Environment, Computing in Science & Engineering, vol. 9, no. 3, pp. 90-95, 2007.

<a id="seaborn">[32]</a>
Waskom ML, (2021). seaborn: statistical data visualization. Journal of Open Source Software, 6(60), 3021, https://doi.org/10.21105/joss.03021.

<a id="cytoscape">[33]</a>
Shannon P, et al. Cytoscape: a software environment for integrated models of biomolecular interaction networks. Genome Res. 2003 Nov;13(11):2498-504. doi: 10.1101/gr.1239303. PMID: 14597658; PMCID: PMC403769.

<a id="string">[34]</a>
Szklarczyk D et al. STRING database in 2021: customizable protein–protein networks. Nucleic Acids Res. 2021;49:D605–D612. doi:10.1093/nar/gkaa1074

<a id="biogrid">[35]</a>
Oughtred R, et al. The BioGRID database: A comprehensive biomedical resource of curated protein, genetic, and chemical interactions. Protein Sci. 2021 Jan;30(1):187-200. doi: 10.1002/pro.3978. Epub 2020 Nov 23. PMID: 33070389; PMCID: PMC7737760.

<a id="intact">[36]</a>
Orchard S, et al. The MIntAct project--IntAct as a common curation platform for 11 molecular interaction databases. Nucleic Acids Res. 2014 Jan;42(Database issue):D358-63. doi: 10.1093/nar/gkt1115. Epub 2013 Nov 13. PMID: 24234451; PMCID: PMC3965093.

<a id="regnet">[37]</a>
Seifert M, & Beyer A (2018). regNet: an R package for network-based propagation of gene expression alterations. Bioinformatics, 34(2), 308–311. DOI: 10.1093/bioinformatics/btx544.

<a id="trrust">[38]</a>
Han H, et al. TRRUST v2: an expanded reference database of human and mouse transcriptional regulatory interactions. Nucleic Acids Res. 2018 Jan 4;46(D1):D380-D386. doi: 10.1093/nar/gkx1013. PMID: 29087512; PMCID: PMC5753191.

<a id="wgcna">[39]</a>
Langfelder P & Horvath S. WGCNA: an R package for weighted correlation network analysis. BMC Bioinformatics. 2008 Dec 29;9:559. doi: 10.1186/1471-2105-9-559. PMID: 19114008; PMCID: PMC2631488.

<a id="mcode">[40]</a>
Bader GD & Hogue CW (2003). An automated method for finding molecular complexes in large protein interaction networks. BMC Bioinformatics, 4(2), 1-11.

<a id="gephi">[41]</a>
Bastian M et al. (2009). Gephi: an open source software for exploring and manipulating networks. Proceedings of the International AAAI Conference on Web and Social Media, 3(1), 361-362.

<a id="igraph">[42]</a>
Csárdi G et al. (2026). igraph: Network Analysis and Visualization in R. doi:10.5281/zenodo.7682609. 

<a id="ggraph">[43]</a>
Pedersen T (2025). ggraph: An Implementation of Grammar of Graphics for Graphs and Networks. R package version 2.2.2.9000, https://ggraph.data-imaginist.com.

<a id="cluego">[44]</a>
Bindea G et al. ClueGO: a Cytoscape plug-in to decipher functionally grouped gene ontology and pathway annotation networks. Bioinformatics. 2009 Apr 15;25(8):1091-3. doi: 10.1093/bioinformatics/btp101. Epub 2009 Feb 23. PMID: 19237447; PMCID: PMC2666812.

<a id="clinvar">[45]</a>
Landrum MJ et al. ClinVar: public archive of relationships among sequence variation and human phenotype. Nucleic Acids Res. 2014 Jan 1;42(1):D980-5. doi: 10.1093/nar/gkt1113. [PubMed PMID: 24234437] 

<a id="gtex">[46]</a>
GTEx Consortium. The Genotype-Tissue Expression (GTEx) project. Nat Genet. 2013 Jun;45(6):580-5. doi: 10.1038/ng.2653. PMID: 23715323; PMCID: PMC4010069.

<a id="humanproteinatlas">[47]</a>
The Human Protein Atlas. (2026). The Human Protein Atlas. https://www.proteinatlas.org/

<a id="mixomics">[48]</a>
Rohart F et al. mixOmics: An R package for ‘omics feature selection and multiple data integration. PLoS Comput Biol. 2017;13:e1005752. doi:10.1371/journal.pcbi.1005752

<a id="multiassay">[49]</a>
Ramos M, et al. (2017). MultiAssayExperiment: building data infrastructure for integrative omics in Bioconductor. Cancer Research, 77(9), e39-e42.

<a id="mofa2">[50]</a>
Argelaguet R et al. Multi-Omics Factor Analysis—a framework for unsupervised integration of multi-omics data sets. Mol Syst Biol. 2018;14:e8124. doi:10.15252/msb.20178124

<a id="mofaplus">[51]</a>
Argelaguet R, et al. (2020). MOFA+: a statistical framework for comprehensive integration of multi-modal single-cell data. Genome Biology, 21(1), 111. doi.org

<a id="scikit">[52]</a>
Pedregosa F. Scikit-learn: Machine Learning in Python. JMLR 12(85):2825−2830, 2011.

<a id="heatmap">[53]</a>
Gu Z, et al. “Complex heatmaps reveal patterns and correlations in multidimensional genomic data.” Bioinformatics. (2016) doi:10.1093/bioinformatics/btw313.

<a id="plotly">[54]</a>
Plotly Technologies Inc. Collaborative data science. Montréal, QC, 2015. https://plot.ly.

<a id="keggmapper">[55]</a>
Kanehisa, M. and Sato, Y.; KEGG Mapper for inferring cellular functions from protein sequences. Protein Sci. 29, 28-35 (2020).

<a id="pathvisio">[56]</a>
Kutmon M, et al (2015). PathVisio 3: an extendable pathway analysis toolbox. PLoS Comput Biol, 11(2): e1004085. DOI: 10.1371/journal.pcbi.1004085 (PubMed: 25706687).

<a id="github">[57]</a>
github, 2020. GitHub, Available at: https://github.com/

<a id="figshare">[58]</a>
Figshare. (n.d.). _Figshare_ [Data repository]. Retrieved December 16, 2025, from https://figshare.com

<a id="snakemake">[59]</a>
Mölder F et al. Sustainable data analysis with Snakemake [version 3; peer review: 2 approved]. F1000Research 2025, 10:33 (https://doi.org/10.12688/f1000research.29032.3)

<a id="nextflow">[60]</a>
Di Tommaso, P et al. (2017). Nextflow enables reproducible computational workflows. Nature Biotechnology, 35(4), 316-319. doi.org

<a id="geo">[61]</a>
Clough E, et al. NCBI GEO: archive for gene expression and epigenomics data sets: 23-year update
Nucleic Acid Res. 2023 Nov 2;52(D1):D138–D144.

<a id="arrayexpress">[62]</a>
Parkinson H, et al. ArrayExpress--a public database of microarray experiments and gene expression profiles. Nucleic Acids Res. 2007 Jan;35(Database issue):D747-50. doi: 10.1093/nar/gkl995. Epub 2006 Nov 28. PMID: 17132828; PMCID: PMC1716725.

<a id="sra">[63]</a>
Leinonen R, Sugawara H, Shumway M; International Nucleotide Sequence Database Collaboration. The sequence read archive. Nucleic Acids Res. 2011 Jan;39(Database issue):D19-21. doi: 10.1093/nar/gkq1019. Epub 2010 Nov 9. PMID: 21062823; PMCID: PMC3013647.