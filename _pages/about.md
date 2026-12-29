---
layout: about
title: about
permalink: /
subtitle: Instructor in Medicine, Dana-Farber Cancer Institute

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info:

selected_papers: false # rendered manually in the body below so Funding can sit beneath it
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # news section removed
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
  /* keep the headshot modest so it balances a short bio (no big white gap) */
  .profile { max-width: 168px; }
  .profile img { width: 100%; height: auto; }
  /* lift the photo next to the subtitle, except on phones where it would cover the text */
  @media (min-width: 576px) { .profile { margin-top: -1.75rem; } }
</style>

My research is at the interface of genomics, machine learning, and network biology. I often combine tools from these disciplines to address fundamental questions about the functioning of biological systems. I develop open-source, parallel software that leverages high-dimensional biological data to model regulatory genomics, small molecule dynamics, and metabolism in time and space.

My primary appointment is in the Department of Medical Oncology at Dana-Farber Cancer Institute, with secondary appointments in the Department of Biostatistics at Harvard T.H. Chan School of Public Health, Harvard Medical School, and the Broad Institute.

<div style="clear: both;"></div>

<div style="display:flex; flex-wrap:wrap; gap:1rem; margin:0.5rem 0 2.25rem;">
  <div style="flex:1 1 230px; background:rgba(77,171,247,0.10); border:1px solid rgba(77,171,247,0.28); border-radius:12px; padding:1rem 1.25rem;">
    <h2 style="margin:0 0 .5rem; font-size:1.75rem; color:var(--accent-blue);">Biology</h2>
    <ul style="margin:0; padding-left:1.1rem; line-height:1.6;">
      <li>Metabolic modeling in time and space</li>
      <li>Gene regulatory networks</li>
      <li>Protein&ndash;protein interactions</li>
      <li>Kidney cancer</li>
      <li>Pharmacogenomics</li>
    </ul>
  </div>
  <div style="flex:1 1 230px; background:rgba(47,158,68,0.10); border:1px solid rgba(47,158,68,0.28); border-radius:12px; padding:1rem 1.25rem;">
    <h2 style="margin:0 0 .5rem; font-size:1.75rem; color:var(--accent-green);">Methods</h2>
    <ul style="margin:0; padding-left:1.1rem; line-height:1.6;">
      <li>Optimization (linear &amp; dynamic programming)</li>
      <li>High-dimensional statistics</li>
      <li>Machine learning</li>
      <li>Recommender systems</li>
      <li>Graphs &amp; hypergraphs</li>
      <li>Complexity</li>
    </ul>
  </div>
  <div style="flex:1 1 230px; background:rgba(151,117,250,0.10); border:1px solid rgba(151,117,250,0.28); border-radius:12px; padding:1rem 1.25rem;">
    <h2 style="margin:0 0 .7rem; font-size:1.75rem; color:var(--accent-violet);">Frameworks</h2>
    <div style="display:flex; flex-wrap:wrap; gap:.4rem;">
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">Django</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">Pydantic</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">DSPy</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">Vector database</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">Bootstrap</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">Nextflow</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">JupyterHub</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">CUDA</span>
      <span style="background:rgba(151,117,250,0.16); border:1px solid rgba(151,117,250,0.32); border-radius:999px; padding:.25rem .7rem; font-size:.9rem;">OpenMP</span>
    </div>
  </div>
</div>

## Selected publications

<div class="publications">

{% bibliography --query @*[selected=true] --group_by none %}

</div>

<div style="height: 2.75rem;"></div>

## Open-source contributions

I contribute to community-driven scientific software, including:

- [The Network Zoo](https://github.com/netZoo) — multilingual package for the inference and analysis of gene regulatory networks (R, Python, MATLAB, C)
- [The COBRA Toolbox](https://github.com/opencobra/cobratoolbox) — constraint-based reconstruction and analysis of metabolic networks in MATLAB
- [COBRApy](https://github.com/opencobra/cobrapy) — constraint-based modeling of biological networks in Python
- [COVID-19 Review Consortium](https://github.com/greenelab/covid19-review) — collaborative, version-controlled living review of the COVID-19 literature

<div style="height: 2.75rem;"></div>

## Recent talks

- Clinical Computational Oncology, Dana-Farber Cancer Institute — 2026
- Cancer Data Science, Broad Institute — 2026
- PGSAO, Dana-Farber Cancer Institute — 2026
- Early Career Investigators Symposium, Dana-Farber Cancer Institute — 2023
- Program in Quantitative Genetics, Harvard T.H. Chan School of Public Health — 2022
- BioC, the Bioconductor conference — 2022

<div style="height: 2.75rem;"></div>

## Professional societies

<div class="society-logos" style="display:flex; flex-wrap:wrap; gap:2.5rem; align-items:center; margin-top:1.5rem;">
  <a href="https://www.iscb.org/" target="_blank" rel="noopener noreferrer" title="International Society for Computational Biology">
    <img src="/assets/img/societies/iscb.png" alt="International Society for Computational Biology (ISCB)" style="height:56px; width:auto;" loading="lazy">
  </a>
  <a href="https://www.iscbsc.org/" target="_blank" rel="noopener noreferrer" title="ISCB Student Council">
    <img src="/assets/img/societies/iscbsc.png" alt="ISCB Student Council (ISCB-SC)" style="height:52px; width:auto;" loading="lazy">
  </a>
  <a href="https://www.fip.org/" target="_blank" rel="noopener noreferrer" title="International Pharmaceutical Federation (FIP)">
    <img src="/assets/img/societies/fip.svg" alt="International Pharmaceutical Federation (FIP)" style="height:58px; width:auto;" loading="lazy">
  </a>
  <a href="https://www.ipsf.org/" target="_blank" rel="noopener noreferrer" title="International Pharmaceutical Students' Federation">
    <img src="/assets/img/societies/ipsf.png" alt="International Pharmaceutical Students' Federation (IPSF)" style="height:50px; width:auto;" loading="lazy">
  </a>
</div>

<div style="height: 4.5rem;"></div>

## Funding & support

<div class="funding-logos" style="display:flex; flex-wrap:wrap; gap:2.5rem; align-items:center; margin-top:1.5rem;">
  <a href="https://www.nih.gov/" target="_blank" rel="noopener noreferrer" title="National Institutes of Health">
    <img src="/assets/img/funding/nih.png" alt="National Institutes of Health (NIH)" style="height:64px; width:auto;" loading="lazy">
  </a>
  <a href="https://aws.amazon.com/" target="_blank" rel="noopener noreferrer" title="Amazon Web Services">
    <img src="/assets/img/funding/aws.png" alt="Amazon Web Services (AWS)" style="height:52px; width:auto;" loading="lazy">
  </a>
  <a href="https://phylo.bio/" target="_blank" rel="noopener noreferrer" title="Phylo">
    <img src="/assets/img/funding/phylo.png" alt="Phylo" style="height:58px; width:auto;" loading="lazy">
  </a>
</div>

<div style="height: 2.75rem;"></div>
