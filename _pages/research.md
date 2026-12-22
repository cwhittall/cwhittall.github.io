---
title: "Gravitational Wave Astronomy"
permalink: /research/
author_profile: true
---
<head>
    <style>
        img {
            padding-top: 10px; 
			padding-bottom:0px;
        }
		
		blockquote  {
			font-size: 0.9em !important;
		}
		
		figure {
            display: inline-block; /* Keeps the image and caption together */
            text-align: center;    /* Centers the caption below the image */
            margin: 5px;         /* Adds space around the figure */
        }

        figcaption {
            font-size: 0.75em;     /* Makes the font smaller for the caption */
            color: #555;          /* Optional: sets a light gray color for the text */
        }
    </style>
	
</head>

<figure>
        <img src="../images/bbh_merger_msoft_designer.png" alt="Binary black hole merger">
        <figcaption>Merging black holes emit gravitational waves. Impression generated using Microsoft Designer AI.</figcaption>
</figure>

<div>
<blockquote cite="https://eprints.soton.ac.uk/494760/">
"Shortly before 5AM local time on the 14th September 2015, a small disturbance was
noted at the LIGO facility in Livingston, Louisiana. The sophisticated instruments
contained within the site’s 4km long arms had detected changes in their length of barely
1 part per 10^21, around one thousandth of the width of a proton. On the other side
of the United States, Livingston’s sister facility at Hanford, Washington, detected the
same event 7ms later. Subsequent analysis would identify the origin of this disturbance
as the merger of two black holes, with masses approximately 36 and 29 times that of
the Sun, in a galaxy 1.3 billion light years away..." <i> from Chapter 1 of my <a href="https://eprints.soton.ac.uk/494760/">PhD thesis</a>.</i>
</blockquote>
</div>

The landmark first direct detection of gravitational waves by the LIGO and Virgo collaborations in 2015 opened a unique window into the population of binary black holes and neutron stars in our universe, and the strong gravitational fields that surround them. This achievement -- and the continued success of gravitational wave astronomy -- relies critically on our ability to accurately predict the gravitational wave emission from astrophysical sources. You can read about my efforts in this area below:

<head>
    <title>Gravitational self-force</title>
    <style>
        .collapsible {
            border: 1px solid #ccc;
            border-radius: 5px;
            margin: 10px 0;
            overflow: hidden;
        }

        .header {
            background-color: #f0f0f0;
            padding: 10px;
            cursor: pointer;
            font-weight: bold;
        }

        .content {
            display: none; /* Hidden by default */
            padding: 10px;
            background-color: #fff;
        }

        .content.visible {
            display: block; /* Show content when toggled */
        }
    </style>
</head>
<body>
    <div class="collapsible">
        <div class="header" onclick="toggleCollapsible(this)">
            Gravitational self-force
        </div>
        <div class="content">
            <p>Gravitational self-force (GSF) is an approach for modelling the general relativistic dynamics of binary systems where one object is significantly more massive than the other. The primary astrophysical application of GSF is in the modelling of intermediate and extreme mass-ratio inspirals (IMRIs and EMRIs), promising classes of observational targets for the planned space-based gravitational wave detector, LISA. </p>

            <p>GSF is a perturbative approach in which quantities are expanded in powers of the small mass ratio between the two bodies, and phase-accurate EMRI models require us to include effects through second order in the mass ratio (the first <i>post-adiabatic</i> order). My current research involves contributing to these second-order self-force calculations, in particular the construction of the second-order source from the first-order metric perturbation.  </p>
        </div>
    </div>

    <script>
        function toggleCollapsible(header) {
            const content = header.nextElementSibling;
            content.classList.toggle('visible');
        }
    </script>
</body>

<body>
    <div class="collapsible">
        <div class="header" onclick="toggleCollapsible(this)">
            Rapid waveform generation
        </div>
        <div class="content">
            <p>In order to identify gravitational wave events from detector data, and to accurately estimate the parameters of the source responsible, we may have to calculate the gravitational waveform for in excess of millions of different binary configurations. It is therefore essential that our waveform models are not only accurate, but also sufficiently fast to evaluate as and when required.</p>

            <p>In the case of EMRI waveforms, the problem of rapid waveform generation admits a natural solution through the use of a two-timescale expansion. The expensive gravitational self-force calculations are performed along "snapshot" geodesic orbits ahead of time, and the results can then be used to compute inspiral waveforms quickly by evolving the binary's trajectory through a sequence of snapshot geodesics in a fast <i>online</i> step. This approach is exploited by the <a href="https://fastemriwaveforms.readthedocs.io/en/latest/">FastEMRIWaveforms</a> (FEW) framework, with which EMRI waveforms can be computed in milliseconds using GPU acceleration. My contributions to FEW include assisting with the implementation of the first data-analysis-ready post-adiabatic self-force waveform model, <a href="https://github.com/BlackHolePerturbationToolkit/FastEMRIWaveforms/releases#release-v2.2.0">Circ1PAT1R</a>. </p>

            <p>I am also interested in developing <i>surrogate</i> waveform models, which are secondary models trained on a bank of calibration waveforms with the aim of accurately predicting the output of the original waveform model for any set of input parameters. As with FEW, this approach relies on an offline/online split: the surrogate is sufficiently fast to evaluate on demand during search/parameter estimation, while the original, much slower, waveform model is only needed to create the calibration data in advance. My work in this area includes the creation of <a href="/publication/2604-14270">SEOBNRv5PHM_NNSur7dq10</a>, a surrogate of the effective-one-body model SEOBNRv5PHM describing generically spin-precessing black hole binaries, exploiting artificial neural networks for interpolation across its 7-dimensional intrinsic parameter space. I am actively interested in applying reduced-order surrogate techniques to the problem of interpolating offline self-force data across the parameter space of orbits, allowing for more accurate and rapid interpolants while minimising the number of expensive offline self-force calculations required. </p>

           
        </div>
    </div>
</body>

<body>
    <div class="collapsible">
        <div class="header" onclick="toggleCollapsible(this)">
            Gravitational scattering
        </div>
        <div class="content">
			<p>In recent years, growing attention has been paid to the problem of black hole <i>scattering</i>, where the two black holes interact but avoid merging and then move apart for ever after. Scattering events are less significant observational candidates compared to inspirals, but are excellent theoretical probes of the strong-field gravitational potential in the vicinity of black holes. Information about the universal gravitational interaction can be extracted from scattering simulations, and multiple pathways have been proposed through which GSF scatter calculations can improve our models of compact binary inspirals, even for <i>comparable mass</i> binaries such as those detected by LIGO and Virgo.</p>

			<p>My research in this area focuses on developing numerical methods to calculate the self-force experienced during scatter interactions. As part of my PhD research, I <a href="/publication/2305-09724">investigated</a> the challenges faced when extending existing Fourier-domain techniques developed for bound-orbit self-force calculations to the scatter problem, and demonstrated how these could be overcome to enable a calculation of the self-force along scatter orbits in a scalar-field toy model. I then applied this method as part of <a href="/publication/2406-08363">work</a> that illustrated an approach to extend the range of validity of weak-field post-Minkowskian expansions by incorporating information from self-force calculations along strong-field scatter orbits. I continue to work towards a calculation of the gravitational self-force along scatter orbits.</p>

            
        </div>
    </div>
</body>
