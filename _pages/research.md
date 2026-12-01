---
title: "Research"
permalink: /research/
author_profile: true
---

<style>
/* These rules apply only to this Research page. */
#research-overview .research-intro {
  font-size: 1.05em;
  line-height: 1.65;
}

#research-overview .research-context {
  margin-bottom: 1.5rem;
}

#research-overview .research-theme {
  display: grid;
  grid-template-columns: minmax(0, 0.8fr) minmax(0, 1.7fr);
  gap: 1.5rem;
  align-items: center;
  margin: 1.25rem 0;
  padding: 1.25rem;
  border: 1px solid #e2e7e9;
  border-radius: 6px;
  background: #f6f8f9;
}

#research-overview .research-theme figure {
  min-width: 0;
  margin: 0;
}

#research-overview .research-theme img {
  display: block;
  width: 100%;
  height: auto;
  margin: 0;
  border: 0;
}

#research-overview .research-theme figcaption {
  margin-top: 0.5rem;
  color: #59636b;
  font-size: 0.8em;
  line-height: 1.5;
  text-align: left;
}

#research-overview .research-theme-text {
  min-width: 0;
}

#research-overview .research-theme h2 {
  margin: 0 0 0.5rem;
  padding: 0;
  border: 0;
  font-size: 1.1em;
  line-height: 1.4;
}

#research-overview .research-theme p {
  margin: 0 0 0.75rem;
}

#research-overview .research-theme .research-more {
  margin: 0;
}

#research-overview .research-footer {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem 1.5rem;
  margin-top: 1.5rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e7e9;
}

@media (max-width: 640px) {
  #research-overview .research-theme {
    grid-template-columns: minmax(0, 1fr);
    gap: 1rem;
    padding: 1rem;
  }

  #research-overview .research-theme figure {
    width: 100%;
    max-width: 340px;
  }
}
</style>

<div id="research-overview">

  <p class="research-intro">I develop statistical and machine learning methods for <strong>reliable and computationally efficient inference</strong>, with applications in science and engineering.</p>

  <p class="research-context">How can we draw reliable conclusions from imperfect probabilistic models? How can we perform inference when computation or scientific simulations are expensive? These questions connect the five themes below.</p>

  <section class="research-theme" aria-labelledby="robust-inference-title">
    <figure>
      <img src="{{ '/images/research/robust-inference.svg' | relative_url }}" alt="Schematic showing a robust prediction following the main pattern of observations while a standard prediction is pulled towards an outlier.">
      <figcaption>Resistance to outliers. Schematic illustration.</figcaption>
    </figure>
    <div class="research-theme-text">
      <h2 id="robust-inference-title"><a href="{{ '/research/bayesian-robustness/' | relative_url }}">Robust Bayesian inference</a></h2>
      <p>How can we draw reliable conclusions from imperfect models? I develop robust and computationally efficient methods for Gaussian processes, filtering, and simulation-based inference.</p>
      <p class="research-more"><a href="{{ '/research/bayesian-robustness/' | relative_url }}">Explore this theme</a></p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="intractable-models-title">
    <figure>
      <img src="{{ '/images/research/intractable-models.svg' | relative_url }}" alt="Schematic showing simulated parameter samples concentrated within elliptical posterior contours.">
      <figcaption>Learning from simulations. Schematic illustration.</figcaption>
    </figure>
    <div class="research-theme-text">
      <h2 id="intractable-models-title"><a href="{{ '/research/intractable-models/' | relative_url }}">Inference for intractable models</a></h2>
      <p>Complex scientific models often have likelihoods that cannot be evaluated directly. I develop methods for inference using simulations or unnormalised models, with an emphasis on accuracy, robustness, and computational efficiency.</p>
      <p class="research-more"><a href="{{ '/research/intractable-models/' | relative_url }}">Explore this theme</a></p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="probabilistic-numerics-title">
    <figure>
      <img src="{{ '/images/research/probabilistic-numerics.svg' | relative_url }}" alt="Schematic showing a numerical model estimating an unknown function with an uncertainty band between evaluation points.">
      <figcaption>Numerical uncertainty. Schematic illustration.</figcaption>
    </figure>
    <div class="research-theme-text">
      <h2 id="probabilistic-numerics-title"><a href="{{ '/research/PN/' | relative_url }}">Probabilistic numerical methods</a></h2>
      <p>Numerical approximations introduce uncertainty into statistical computation. My work on Bayesian quadrature develops methods that quantify this uncertainty and improve the accuracy and efficiency of integration.</p>
      <p class="research-more"><a href="{{ '/research/PN/' | relative_url }}">Explore this theme</a></p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="transfer-learning-title">
    <figure>
      <img src="{{ '/images/research/transfer-learning.svg' | relative_url }}" alt="Schematic showing two related functions sharing evaluation locations, indicated by aligned sample points.">
      <figcaption>Sharing information across tasks. Schematic illustration.</figcaption>
    </figure>
    <div class="research-theme-text">
      <h2 id="transfer-learning-title"><a href="{{ '/research/multiple-integrals/' | relative_url }}">Transfer learning for Monte Carlo</a></h2>
      <p>Many statistical tasks require computing several related integrals. I study how sharing information across these tasks can improve the accuracy of Monte Carlo estimators.</p>
      <p class="research-more"><a href="{{ '/research/multiple-integrals/' | relative_url }}">Explore this theme</a></p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="stein-method-title">
    <figure>
      <img src="{{ '/images/research/stein-method.svg' | relative_url }}" alt="Schematic comparing two probability distributions through their contours and a collection of sample points.">
      <figcaption>Comparing distributions. Schematic illustration.</figcaption>
    </figure>
    <div class="research-theme-text">
      <h2 id="stein-method-title"><a href="{{ '/research/Stein/' | relative_url }}">Stein's method as a computational tool</a></h2>
      <p>Stein's method provides tools for comparing probability distributions. I use these tools to develop statistical estimators, assess models, and improve sampling algorithms.</p>
      <p class="research-more"><a href="{{ '/research/Stein/' | relative_url }}">Explore this theme</a></p>
    </div>
  </section>

  <div class="research-footer">
    <a href="{{ '/publications/' | relative_url }}">View all publications</a>
    <a href="https://fsml-ucl.github.io/">Meet the research group</a>
  </div>

</div>
