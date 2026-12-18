---
permalink: /
title: ""
excerpt: "About me"
author_profile: true
news_limit: 10
redirect_from:
  - /about/
  - /about.html
---
# **About Me**
Hi, I'm Guanchen Wu. I am a Ph.D. student in Computer Science at [Emory University](https://www.emory.edu/home/index.html), where I am fortunate to be advised by Prof. [Carl Yang](https://www.cs.emory.edu/~jyang71/). I earned my M.S. degree in Computer Science from [Emory University](https://www.emory.edu/home/index.html) in May 2025 and received B.S. degree in Computer Science from the [University of California, Irvine](https://uci.edu/) in March 2023.

My research interests span AI4Health, large language models (LLMs), and graph data mining. Recently, I've begun exploring LLM agents and multimodal models for healthcare.

You can find my CV here: [Guanchen Wu's Curriculum Vitae](../assets/Guanchen_Wu_CV.pdf).

[Email](mailto:guanchen.wu@emory.edu) / [Google Scholar](https://scholar.google.com/citations?hl=en&user=PL2kCSYAAAAJ) / [LinkedIn](https://www.linkedin.com/in/guanchen-wu-4b553a216/)

## **News**
- 10/2026: Our work on foundation model-based fusion of fundus photography and OCT for systemic biomarker prediction has been accepted to [APAO 2027](https://2027.apaophth.org/)!
- 09/2026: Our work on knowledge graph-guided missing MRI imputation for Alzheimer’s disease prediction has been accepted to [BHI 2026](https://bhi.embs.org/2026/)!
- 08/2026: Our work EpiQAL has been accepted to [EMNLP 2026](https://2026.emnlp.org/)!
- 05/2026: Our work EHRBench has been accepted to [KDD 2026 (<span style="color:red;">Oral</span>)](https://kdd2026.kdd.org/)!
- 01/2026: Our recent work on benchmarking LLMs for evidence-grounded epidemiological question answering is available at [preprint](https://arxiv.org/abs/2601.03471)!
- 10/2025: Our work on multi-agent automatic evaluation and model selection for PHI de-identification has been accepted to [Agents4Science 2025](https://agents4science.stanford.edu/) as <span style="color:red;">Spotlight</span>!
- 10/2025: Our work on medical ontology extension using LLMs has been accepted to [BIBM 2025](https://ieeebibm.org/BIBM2025/)!
- 05/2025: Our work on explaining Text-Attributed Graph learning models has been accepted to [ACL 2025](https://2025.aclweb.org/)!
- 05/2025: I have successfully completed my Master’s degree in Computer Science at Emory University.
- 04/2025: The complete paper on LLM-empowered Protected Health Information (PHI) annotation is available at [preprint (accepted by MedInfo 2025)](https://arxiv.org/abs/2504.18569).
- 03/2025: One paper on LLM-empowered Protected Health Information (PHI) annotation has been accepted to [MedInfo 2025](https://medinfo2025.org/).
- 03/2025: I’m excited to continue my journey at Emory as a PhD student in Computer Science, beginning in September 2025.
- 10/2024: Our work on explaining Text-Attributed Graph learning models is available at [preprint](https://arxiv.org/pdf/2410.15268)!
- 09/2024: One paper on ontology extension has been accepted to [Frontiers in Big Data](https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2024.1463543/full).



## **Recent Readings**
- What Life Could Mean to You (Alfred Adler)
- The Razor's Edge (William Somerset Maugham)
- Language Agents: From Next-Token Prediction to Digital Automation (Shunyu Yao)

<script>
document.addEventListener("DOMContentLoaded", function () {
  const limit = {{ page.news_limit | default: 10 }};
  const list = document.querySelector("#news + ul");
  if (!list) return;

  const items = Array.from(list.children);
  if (items.length <= limit) return;

  const olderItems = items.slice(limit);
  let expanded = false;

  list.id = "news-list";

  const button = document.createElement("button");
  button.type = "button";
  button.className = "btn btn--inverse btn--small";
  button.setAttribute("aria-controls", list.id);

  function updateNews() {
    olderItems.forEach(function (item) {
      item.hidden = !expanded;
    });

    button.textContent = expanded
      ? "Show less"
      : "Show more (" + olderItems.length + " older news)";

    button.setAttribute("aria-expanded", String(expanded));
  }

  button.addEventListener("click", function () {
    expanded = !expanded;
    updateNews();
  });

  list.insertAdjacentElement("afterend", button);
  updateNews();
});
</script>

<script defer crossorigin="anonymous" src="https://gw-map-counter.guanchew.chatgpt.site/visit.js" referrerpolicy="no-referrer"></script>
