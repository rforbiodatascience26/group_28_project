# group_28_project

**Project Contributors**

[s263475 - Michele Spanu](https://github.com/Michele-Spanu), [s263489 - Pilar Goñi](https://github.com/pilargoni96), [s2635614 - Roque Lizasoain Vallejo](https://github.com/rklv11), [s263487 - Teodora Ruso Vidal](https://github.com/teoruso)

# Aging Brain: Alzheimer's Disease Transcriptomics

This GitHub repository hosts a project aimed at analysing the Aging Brain data publicly available at <https://aging.brain-map.org/>.

The project focuses on possible transcriptional differences between patients clinically diagnosed with Alzheimer's Disease (AD) and patients with no dementia (noAD). It also includes a prior exploratory analysis of covariates (metadata: age and sex) and protein concentrations. Out of curiosity, we further divided the groups based on presence of reported Traumatic Brain Injuries (TBI) with Loss of Consciousness (LOC) in the patients.

The cohort includes data from four different areas of the brain of the deceased patients: Hippocampus (HIP), Parietal Cortex (PCx), Temporal Cortex (TCx), and Frontal White Matter (FWM). In this project, we only looked at HIP and FWM. The former is where the first signs of neurodegeneration are detected, while the latter is affected only in advanced stages of the disease.\
The results of the analysis were unsatisfactory. This was partly due to the subdivision, which led to small group sizes and made comparisons hard to assess in a statistically meaningful way, and partly because the authors of the original paper also report finding no differences. Nevertheless, in one specific comparison, AD without TBI vs. noAD without TBI, four genes survived multiple-testing correction and were deemed significant: two downregulated and two upregulated in AD. Interestingly, all 4 are uncharacterised genes.

Further efforts should give more weight to these genes. They could be characterised in the lab, or tested for significant differences in other cohorts to validate these results.

The presentation summarising the analysis can be found following this link: <https://rforbiodatascience26.github.io/group_28_project/doc/presentation_.html>

# AI Usage Declaration

LLMs (AI) served as thought partners throughout the project, offering input on selecting thresholds and colour schemes, identifying more efficient alternatives for computationally expensive steps, and giving feedback on our coding approaches. At every stage, the team critically assessed and fully understood each output prior to incorporation. The models used were Claude Sonnet 5.5, ChatGPT 6.2, and Gemini.
