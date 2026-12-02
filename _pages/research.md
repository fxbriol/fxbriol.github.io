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

  <p class="research-intro">My research develops statistical and machine learning methods for reliable and computationally efficient inference, with applications in science and engineering. Below, you can find summaries of my work on a number of research themes. </p>
  <section class="research-theme" aria-labelledby="robust-inference-title">
    <figure>
  <a href="{{ '/images/research/robust-prob-ml.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/images/research/robust-prob-ml.webp' | relative_url }}"
         alt="Kalman filtering with outliers: the robust estimate follows the true state while the standard estimate deviates."
         width="1200" height="1200" loading="lazy" decoding="async">
  </a>
</figure>
    <div class="research-theme-text">
      <h2 id="robust-inference-title"><a href="{{ '/research/bayesian-robustness/' | relative_url }}">Robust probabilistic machine learning</a></h2>
      <p>Model misspecification can undermine both predictions and uncertainty quantification. My research develops probabilistic machine learning methods that are robust to these departures while retaining computational efficiency.</p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="intractable-models-title">
    <figure>
  <a href="{{ '/images/research/simulators.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/images/research/simulators.webp' | relative_url }}"
         alt="Posterior distributions from standard and robust simulation-based inference, with a data histogram and an outlier weighting function."
         width="1200" height="1200" loading="lazy" decoding="async">
  </a>
</figure>
    <div class="research-theme-text">
      <h2 id="intractable-models-title"><a href="{{ '/research/intractable-models/' | relative_url }}">Inference for intractable models and simulators</a></h2>
      <p>Complex scientific models often have likelihoods that cannot be evaluated directly, making standard inference methods impractical. My research develops methods for learning about these models using simulations or unnormalised densities, with a focus on balancing statistical accuracy, robustness, and computational cost.</p>
     </div>
  </section>

  <section class="research-theme" aria-labelledby="probabilistic-numerics-title">
    <figure>
  <a href="{{ '/images/research/bayesian-pn.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/images/research/bayesian-pn.webp' | relative_url }}"
         alt="Two-stage conditional Bayesian quadrature: Gaussian process estimates of integrands are combined into an uncertain conditional expectation."
         width="1200" height="1200" loading="lazy" decoding="async">
  </a>
</figure>
    <div class="research-theme-text">
      <h2 id="probabilistic-numerics-title"><a href="{{ '/research/PN/' | relative_url }}">Bayesian probabilistic numerical methods</a></h2>
      <p>Numerical computation underpins statistics and machine learning, but computational constraints often force us to work with approximations. My research studies how probabilistic modelling can guide the design of numerical algorithms, quantify their uncertainty, and propagate this uncertainty through inference, learning, and prediction.</p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="transfer-learning-title">
    <figure>
  <a href="{{ '/images/research/transfer-learning.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/images/research/transfer-learning.webp' | relative_url }}"
         alt="Two spherical illumination plots showing the five-output Bayesian quadrature approximations of related integrands."
         width="1200" height="1200" loading="lazy" decoding="async">
  </a>
</figure>
    <div class="research-theme-text">
      <h2 id="transfer-learning-title"><a href="{{ '/research/multiple-integrals/' | relative_url }}">Monte Carlo methods for related tasks</a></h2>
      <p>Many statistical tasks require computing several related integrals. My research studies how sharing information across these tasks can improve the accuracy of Monte Carlo estimators.</p>
    </div>
  </section>

  <section class="research-theme" aria-labelledby="stein-method-title">
    <figure>
  <a href="{{ '/images/research/stein.svg' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/images/research/stein.webp' | relative_url }}"
         alt="Stein Point MCMC sample locations distributed across the contours of a multimodal target distribution."
         width="1200" height="1200" loading="lazy" decoding="async">
  </a>
</figure>
    <div class="research-theme-text">
      <h2 id="stein-method-title"><a href="{{ '/research/Stein/' | relative_url }}">Stein's method as a computational tool</a></h2>
      <p>Stein's method is a tool from probability theory, but is being repurposed as a computational tool for comparing distributions in computational statistics and machine learning. My research demonstrates the advantages of this approach to develop statistical estimators, assess models, and improve sampling algorithms.</p>
    </div>
  </section>

  <div class="research-footer">
    <a href="{{ '/publications/' | relative_url }}">View my publications</a>
    <a href="https://fsml-ucl.github.io/">Meet my research group</a>
  </div>

</div>
