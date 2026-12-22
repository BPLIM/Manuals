---
title: BPLIM Datasets Guide
author: "Banco de Portugal Microdata Research Laboratory (BPLIM)"
date: "16 December 2026"
format:
  pdf: 
    documentclass: scrartcl
    papersize: A4
    toc: true
    toc-title: Contents
    toc-depth: 3
    number-sections: true   
    pdf-engine: xelatex
  html:
    theme: cosmo
    embed-resources: true
    toc: true
    toc-location: left
    html-math-method: katex
    code-copy: true
    number-sections: true
    
##bibliography: references.bib
##csl: apa-6th-edition
##output:
  ##html_document:
    ##citation_package: citeproc
---


{{< pagebreak >}}


# General Remarks

This Guide describes the datasets available at BPLIM, both those produced and owned by Banco de Portugal and those obtained from external databases that BPLIM has access to through Protocols established with various entities. 

This Guide is intended to complement the information provided in the [**Guide for Researchers**](https://github.com/BPLIM/Manuals/tree/master/Guides/01_Guide_for_Researchers), published by BPLIM, which describes the functioning of BPLIM, including the process of accessing data, types of anonymization, output control rules, among other topics. We **strongly recommend that researchers carefully read the Guide for Researchers** before proceeding with this Guide.

In section 3.5 of the Guide for Researchers, the different levels of anonymization that BPLIM uses are described. Briefly, BPLIM uses **four levels of anonymization**:

**Level 1**: All information that could lead to the direct identification of statistical units is omitted;

**Level 2**: In addition to Level 1, the values of variables containing sensitive information are replaced by modified values, which are random values that exhibit some correlation with the original values;

**Level 3**: In addition to Level 2, variables may be sorted randomly and independently to break the link between the observations.

**Level 4**: A sample of the data is generated randomly (pseudo-data), respecting only the metadata and the time structure of the original data.


The first part of the Guide outlines the datasets accessible to Internal and External Researchers, including a brief description of the data, their characteristics, the available time range, the confidentiality classification, the levels of anonymization applied. These datasets are updated regularly based on a data extraction (“data freeze”), and a versioning system is applied to reflect any changes to the data set. Most datasets have an associated Digital Object Identifier (DOI). 

The second part of the Guide details the additional datasets only available to Internal Researchers, which includes versioned datasets based on a data extraction and datasets in development that are not yet in a versioned format.

   
   
![Summary of External Researcher Access Options](./images/Fluxog.png)


{{< pagebreak >}}



# Datasets Available to Internal and External Researchers


## Central Balance Sheet Database (CB)

The Central Balance Sheet Database is constructed and made available by Banco de Portugal and provides **economic and financial information on non-financial corporations operating in Portugal**. It contains annual data from 2006 onwards, mostly based on information reported through *Informação Empresarial Simplificada* (IES, Simplified Corporate Information). 

Until 2009, data were reported according to the *Plano Oficial de Contabilidade* (POC, Official Chart of Accounts). In 2010, a new accounting system, the *Sistema de Normalização Contabilística* (SNC, Accounting Standards System) was introduced. Consequently, all data reported from 2010 onwards follow the SNC. This structural change is reflected in the organization of the dataset and poses challenges for the comparability of variables over time.

The CB dataset contains data as originally reported by firms. Additional variables available through IES can be provided upon request.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - CB**](https://github.com/BPLIM/Manuals/tree/master/Data/CB).
<br>



![Central Balance Sheet Available Extractions](./images/CB.png)


(1) There are variables that, if requested by an External Researcher, will be anonymized at Level 2.



## Central Balance Sheet Harmonized Panel Data (CBHP)


The Central Balance Sheet Harmonized Panel Data (CBHP) is derived from the Central Balance Sheet Database (CB) and provides **annual firm-level data with variables harmonized over time**.

Unlike CB, which preserves the information as originally reported by firms, CBHP contains variables that have been harmonized to account for the transition between the accounting frameworks in place before and after 2010.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - CBHP**](https://github.com/BPLIM/Manuals/tree/master/Data/CBHP).
<br>

![Central Balance Sheet Harmonized Panel Data Available Extractions](./images/CBHP.png)


## Fast and Exceptional Enterprise Survey (COVID-IREE)

The Fast and Exceptional Enterprise Survey (COVID-IREE) was launched by Statistics Portugal (INE) and the Banco de Portugal aiming to identify the **main effects of the COVID-19 pandemic on key aspects of the enterprises activity**, such as firm's turnover, workforce, prices, credit conditions and the use of Government support measures. This survey was addressed to a representative sample of non-financial firms located in Portugal. The data started being collected with a weekly frequency on April 6-10, 2020 and refers to a fortnight from May 2020 onward.
Although the survey was suspended after July 2020, three new editions were implemented in November 2020, in the first fortnight of February 2021, and in May 2022, given the evolution of the pandemic situation.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - IREE**](https://github.com/BPLIM/Manuals/tree/master/Data/IREE).
<br>



![COVID-IREE Available Extractions](./images/IREE.png)

{{< pagebreak >}}


## The Incentives Systems (SI)

The Incentives Systems (SI) data includes information for **projects submitted to the incentives systems** funded by the European Regional Development Fund (ERDF) within the QREN (2007-2013) framework and the European Regional Development Fund and European Social Fund (ESF) within the PT2020 (2014-2020) framework. The data include information on both approved and non-approved applications. The dataset made available by BPLIM corresponds to a data freeze at a certain moment. The QREN data will no longer be subject to updates and corresponds to a freeze that occurred on September 2017. The PT2020 data is updated annually.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - SI**](https://github.com/BPLIM/Manuals/tree/master/Data/SI).
<br>



![Incentives Systems Available Extractions](./images/SI.png)



## Entreprise Groups Database (GE)

The Enterprise Groups Database (GE) is constructed and made available by Banco de Portugal and provides **information on the participations in equity capital and voting rights of non-financial corporations operating in Portugal**. This dataset contains annual data from 2014 onwards and is based on the information reported through Informação Empresarial Simplificada (IES, Simplified Corporate Information).

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - GE**](https://github.com/BPLIM/Manuals/tree/master/Data/GE).
<br>



![Entreprise Groups Database Available Extractions](./images/GE.png)


{{< pagebreak >}}


## Spanish and Portuguese Companies Microdata (iBACH)

The Spanish and Portuguese Companies Microdata (iBACH) contains **economic and financial granular information on non-financial Spanish and Portuguese corporations**. This dataset derives from BACH database. BACH is a database of aggregated and harmonized accounting data of non-financial companies, based on national accounting standards (individual annual accounts). 

This dataset is also made available by the [**Banco de España Data Laboratory - BELab**](https://www.bde.es/wbe/en/para-ciudadano/servicios/belab/contenido/microdatos-disponibles/microdatos-de-empresas-espanolas-y-portuguesas--ibach-.html).

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - iBACH**](https://github.com/BPLIM/Manuals/tree/master/Data/iBACH).
<br>



![iBACH Available Extractions](./images/iBACH.png)



## Central Credit Register Database (CRC)

The Central Credit Register Database (CRC) reports **credit supplied by credit-granting institutions in Portugal**. Data are collected monthly with the objective of supporting participating institutions in assessing credit risk.

While the Central Credit Register collects information on credit granted to both firms and individuals, this dataset includes only credit granted to firms. Information on credit granted to individuals is classified as high confidentiality data, thus it is only available for Internal Researchers and in a non-versioned format. Data on credit granted to firms are available at three levels of granularity: **exposure**, **firm-bank**, and **firm**. The exposure-level data is only available to Internal Researchers.

The introduction of a new reporting system in September 2018 led to significant changes in data collection and reporting practices. Consequently, a new harmonized product (HCRC) was created to provide a consistent series across reporting frameworks, and CRC dataset was no longer updated.

A revised version of the product (V2) was released in 2026, incorporating harmonized aggregation procedures and methodological improvements, at the firm and firm–bank level.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - CRC**](https://github.com/BPLIM/Manuals/tree/master/Data/CRC).
<br>


![CRC Available Extractions](./images/CRC.png)


## Harmonized Central Credit Register (HCRC)

The Harmonized Central Credit Register Database (HCRC) is derived from the Central Credit Register Database (CRC) and was developed to allow **longitudinal analyses of credit activity**. Over time, credit reporting to the CRC has undergone substantial changes in coverage, reporting requirements, and methodology, which may affect data comparability across periods. To address these challenges, the HCRC applies harmonized definitions and aggregation rules to maximize consistency over time. 

Although full comparability cannot be guaranteed, the harmonization procedures are designed to reduce, as far as possible, the impact of changes in reporting practices. The dataset is updated annually, covers the period from 2009 onward, and provides information aggregated at the **exposure**, **firm-bank**, and **firm** level. The exposure-level data is only available to Internal Researchers.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - HCRC**](https://github.com/BPLIM/Manuals/tree/master/Data/HCRC).
<br>



![HCRC Available Extractions](./images/HCRC.png)



## Historical Series of Portuguese Banking Sector (SLB)

The Historical Series of the Portuguese Banking Sector (SLB) database reports, **on a consolidated basis, a wide range of information on banks' financial statements** (i.e., balance sheet, income statement, and solvency), **loans to customers, interest rates, human resources, branch networks, and payment systems**. The data are collected and compiled by Banco de Portugal to construct historical statistical series on the Portuguese banking sector.

The SLB dataset covers the period from 1990 onward and is available at an annual frequency. For some tables (i.e., balance sheet, income statement, solvency, loans to customers, and interest rates), data are also available at a quarterly frequency. The dataset is updated annually.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - SLB**](https://github.com/BPLIM/Manuals/tree/master/Data/SLB).
<br>



![SLB Available Extractions](./images/SLB.png)



## Individual MFI Balance Sheet Items Portugal (iBSIPT)

The Individual MFI Balance Sheet Items Portugal (iBSIPT) database reports, **on an individual basis, detailed balance sheet information for Monetary Financial Institutions (MFIs) operating in Portugal**. The dataset provides monthly outstanding amounts of balance sheet items, broken down by counterparty sector and residency and, for selected items, by original maturity.

The iBSIPT dataset covers the period from December 2014 onward and is available at a monthly frequency. The dataset was first made available by BPLIM in 2026 and replaces the discontinued Bank Balance Sheet Database (BBS), which was a similar dataset with coverage from 1997 to 2023.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - iBSIPT**](https://github.com/BPLIM/Manuals/tree/master/Data/iBSIPT).
<br>



![iBSIPT Available Extractions](./images/iBSIPT.png)

***Bank Balance Sheet (BBS)– Discontinued***

The Bank Balance Sheet Database (BBS) reports, on an individual basis, detailed information on the assets and liabilities of MFIs operating in Portugal. The dataset contains monthly data from 1997 to December 2023. The BBS has been discontinued and is no longer updated.

For more information on this dataset, please refer to the **Manuals and Auxiliary Documentation** (metadata files, variable descriptions) available in the [**BPLIM Github Repository - BBS**](https://github.com/BPLIM/Manuals/tree/master/Data/BBS).

<br>



![BBS Extractions](./images/BBS.png)


## Summary


![Summary of Datasets Available to Internal and External Researchers](./images/summary_ext.png)

{{< pagebreak >}}




# Datasets Available only to Internal Researchers


![Additional Datasets Available to Internal Researchers](./images/internal.png)



## Versioned

### Supermarket Daily Prices (SDP)

The Supermarket Daily Prices (**SDP**) database provides **daily data on the prices of food and beverage products** sold in eight supermarkets in Portugal: Aldi, Auchan, Continente, Froiz, Intermarché, Minipreço, Pingo Doce, and Supercor. This information is webscraped from the supermarkets' online stores by BPLIM. Data availability may vary over time, as some supermarkets may no longer be covered.

This dataset covers the period from 2021 onward and is updated annually for research purposes.

Although this dataset is primarily intended for internal use, it may exceptionally be made available to External Researchers if the research project involves at least one Internal Co-author or addresses a topic considered relevant to Banco de Portugal’s research agenda.


### Matched Supermarket Daily Prices (MSDP)

The Matched Supermarket Daily Prices (MSDP) derives from the Supermarket Daily Prices (**SDP**) and provides **daily prices for identical food and beverage products matched across two or more supermarkets**, enabling price comparisons between them.

This dataset covers the period from 2021 onward and is updated annually for research purposes.

Although this dataset is primarily intended for internal use, it may exceptionally be made available to External Researchers if the research project involves at least one Internal Co-author or addresses a topic considered relevant to Banco de Portugal’s research agenda.


## Non-versioned (in development)


### Statistical Central Credit Register (CRCE)

The reporting of credit information to the Central Credit Register has evolved over time, with substantial changes in coverage, reporting requirements, and methodology. In December 2018, the reporting framework shifted from an exposure-based approach to a contract-based one. At the same time, additional information began to be collected, including, for example, interest rates. These changes introduced a structural break in the series, with the new data becoming available from January 2019 onwards.

The Statistical Central Credit Register (CRCE) database contains **detailed information on loans, as well as the associated guarantees and collateral**, and is available from January 2019 onwards. Unlike previous datasets, the CRCE was specifically designed and structured to support the production of official statistics on credit granted in Portugal. It covers both firms and individuals and provides information at the contract-debtor level.


### E-Fatura

E-Fatura data are received under a protocol between Banco de Portugal and Statistics Portugal (INE). The dataset contains **monthly information on invoices issued by entities with their headquarters or a permanent establishment in Portugal**. The information is aggregated by the anonymized tax identification number (*NIF*) of the issuer (for legal persons only) and the acquirer.

Before sharing the data with Banco de Portugal, INE performs data cleaning procedures, including the imputation of missing values and the treatment of outliers.

E-Fatura dataset is subject to additional access restrictions, and is only  available to Internal Researchers. 


### Social Security Microdata (SS)

Social Security Microdata (SS) are received under a protocol between Banco de Portugal and the Social Security Institute. The dataset provides **monthly information on wage records, Social Security transfers, and individuals' classification for contribution purposes** from January 2010 onward. **Information on pensions** is available from January 2017 onward.

SS dataset is subject to additional access restrictions, and is only  available to Internal Researchers. 


### Institute for Employment and Vocational Training Database (IEFP)

IEFP data cover **job applications, job offers, interventions, and calls** managed through the information system of the Institute for Employment and Vocational Training (IEFP).

The dataset tracks individuals registered with IEFP for job-search purposes and provides information on their interactions with the Institute, including interventions, calls from job centres, and job applications. It also includes information on the outcomes of these interactions.

IEFP dataset is subject to additional access restrictions, and is only  available to Internal Researchers.




