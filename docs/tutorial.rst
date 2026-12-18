.. _sec_tutorial:

=========
Tutorials
=========

There are two main ways of using ``stdgrimmsim``: the
:ref:`command-line interface <sec_cli_tute>` (CLI) and the
:ref:`Python interface <sec_python_tute>`. The CLI is the quickest way to
get a simulated data set, and the Python interface gives you more control.

``stdgrimmsim`` is a fork of `stdpopsim <https://popsim-consortium.github.io/stdpopsim-docs/stable/index.html>`__
with a different catalog, so everything that the
`stdpopsim tutorial <https://popsim-consortium.github.io/stdpopsim-docs/stable/tutorial.html>`__
teaches also works here once you replace ``stdpopsim`` with ``stdgrimmsim``
and pick a species from our :ref:`sec_catalog`. This page walks through the
main features using the species of this catalog; see the stdpopsim tutorial
for more depth on selective sweeps, recapitation and masking.

Every command and code block on this page has been run against the catalog.

.. _sec_cli_tute:

*********************************************
Running ``stdgrimmsim`` from the command-line
*********************************************

Choosing a species
==================

The first thing to do is to choose a species. The ``--help`` option lists
all 32 of them, by ID:

.. command-output:: stdgrimmsim --help
    :ellipsis: 20

The ID of a species is made from the first three letters of the two parts
of its name, so *Zwergus bergensis* is ``ZweBerg`` and *Nixus rhenanus* is ``NixRhe``. The :ref:`sec_catalog` has the full list.

Once we have chosen a species, ``--help`` shows what we can simulate for it:

.. command-output:: stdgrimmsim ZweBerg --help
    :ellipsis: 30

A first simulation
==================

Let's simulate the first megabase of chromosome 1 for five
mountain dwarves, and save the result as a
`tree sequence <https://tskit.dev/learn/>`__ in the file ``dwarves.trees``.

.. code-block:: console

    $ stdgrimmsim ZweBerg -c 1 --right 1000000 -o dwarves.trees pop_0:5

Since we did not choose a demographic model, this used a single population
(called ``pop_0``) of constant size, with the effective population size of
the species. The sample ``pop_0:5`` asks for five individuals, and since
the species is diploid the tree sequence has ten sample genomes. Without
``-o`` the tree sequence is written to standard output, so you will usually
want to give a file name.

``stdgrimmsim`` prints a summary of the simulation and a list of citations
before it starts; use ``-q`` to silence this. ``--left`` and ``--right``
choose the part of the chromosome to simulate, and leaving them out
simulates all of it. To simulate a stretch of generic genome with the
average rates of the species instead of a particular chromosome, use ``-L``
with a length in bases, as in ``stdgrimmsim ZweBerg -L 1000000 pop_0:5``.

.. note::

    The species of this catalog are fictional, and some of them combine a
    large population with a high recombination rate. Coalescent simulations
    of whole chromosomes of those species can take a long time, so start
    with a megabase and work up.

Choosing a demographic model
============================

The demographic models of a species are listed by ``--help-models``:

.. command-output:: stdgrimmsim ZweBerg --help-models
    :ellipsis: 30

Models are chosen with ``-d``. Here we use the two population model of the Black Forest and Harz dwarves, which has
populations named ``BlackForest`` and ``Harz``, and sample two individuals
from the first and three from the second, for the second megabase of
chromosome 1:

.. code-block:: console

    $ stdgrimmsim ZweBerg -c 1 --left 1000000 --right 2000000 -o foo.trees \
    $    -d HarzBlackForest_2D12 BlackForest:2 Harz:3

Populations that are not mentioned get no samples. The ``-s`` option sets
the random seed, so that the simulation can be repeated exactly.

.. _sec_cli_vcf_output:

Converting the output
=====================

The output is a tree sequence, which is a compact way of storing the genomes
together with their genealogies, and can be analysed directly with
`tskit <https://tskit.dev/tskit/docs/stable/>`__. If you would rather have a
VCF file, tskit can convert it:

.. code-block:: console

    $ tskit vcf foo.trees | gzip > foo.vcf.gz

Citations
=========

The species of this catalog come from stories, so what is listed under
"please cite" are mostly the encyclopedia pages that describe them, along
with the papers behind stdpopsim and the simulation engine, which are what
a publication should cite. The ``--bibtex`` option writes all of them to a
BibTeX file:

.. code-block:: console

    $ stdgrimmsim ZweBerg -L 100000 -o foo.trees --bibtex foo.bib pop_0:5

.. _sec_slim_scaling_factor:

Using the SLiM engine
=====================

Simulations use the `msprime <https://tskit.dev/msprime/docs/stable/>`__
coalescent simulator by default. The forwards-time simulator
`SLiM <https://messerlab.org/slim/>`__ can be used instead with ``-e slim``,
if it is :ref:`installed <sec_installation>`. The options of the engine go
before the species (after it, ``-e`` is the short form of
``--exclusion-mask``). Forwards-time simulations of
large populations are slow, so it is usual to rescale the simulation with
``--slim-scaling-factor``, which divides population sizes and times by the
factor and multiplies rates by it.


.. code-block:: console

    $ stdgrimmsim -e slim --slim-scaling-factor 200 ZweBerg -c 1 \
    $    --left 1000000 --right 1100000 -o foo.trees \
    $    -d HarzBlackForest_2D12 BlackForest:1 Harz:2

Rescaling is an approximation, and large factors change the results. The
``--slim-script`` option prints the SLiM script instead of running it.

A chromosome that is not diploid
================================

Every species also has a chromosome that is inherited from one parent, such
as ``mountain_mitogenome`` here. It is haploid and does not recombine, so each
sampled individual is a single genome and the whole chromosome has one
genealogy:

.. code-block:: console

    $ stdgrimmsim ZweBerg -c mountain_mitogenome -o mito.trees pop_0:10

.. _sec_python_tute:

*************************************************
Running ``stdgrimmsim`` with the Python interface
*************************************************

The Python interface has the same ingredients as the command line: a
species, a contig, a demographic model, some samples, and an engine to run
the simulation.

.. _sec_tutorial_existing_models:

Running a model from the catalog
================================

We start by choosing a species and looking at its demographic models.

.. code-block:: python

    import stdgrimmsim

    species = stdgrimmsim.get_species("ZweBerg")
    for model in species.demographic_models:
        print(model.id, "-", model.description)
    # BlackForest_1D12 - Single population Schwarzwald dwarf model
    # HarzBlackForest_2D12 - Two population Harz and Schwarzwald dwarf model
    # AlpineDwarfRadiation_3D12 - Three population Alpine dwarf radiation model
    # MineCollapse_1D12 - Single population with multiple bottlenecks from mine collapses
    # IsolationMigration_2D12 - Classic IM model between BlackForest and Harz with asymmetric migration
    # FourMountainRanges_4D12 - Four population stepping-stone model across mountain ranges
    # PostGlacialExpansion_1D12 - Single population exponential growth model post-glacial expansion

We'll use one with several populations, and look at them.

.. code-block:: python

    model = species.get_demographic_model("FourMountainRanges_4D12")
    print(model.num_populations)
    print([pop.name for pop in model.populations])
    # 4
    # ['BlackForest', 'Harz', 'Erzgebirge', 'Alps']

Next we need a contig, which describes the piece of genome to simulate along
with its mutation rate and recombination map. Here it is two megabases of
chromosome 1.

.. code-block:: python

    contig = species.get_contig("1", left=0, right=2_000_000)
    print(contig.mutation_rate)
    print(contig.recombination_map.mean_rate)
    # 2.5e-08
    # 5e-08

Finally we choose the number of individuals to sample from each population
and an engine, and run the simulation.

.. code-block:: python

    samples = {pop.name: 5 for pop in model.populations if pop.allow_samples}
    engine = stdgrimmsim.get_engine("msprime")
    ts = engine.simulate(model, contig, samples, seed=12)
    print(ts.num_samples, ts.num_trees, ts.num_sites)
    # 40 84051 48740

The result is a :class:`tskit.TreeSequence`, with two sample genomes for
each diploid individual. Its coordinates are those of the whole chromosome,
and it has no genealogy outside the region that was simulated.

.. _sec_tutorial_generic_models:

Running a generic model
=======================

It is not necessary to use a model from the catalog. ``stdgrimmsim`` has a
few generic models (see :ref:`sec_api_generic_models`), and any
:class:`msprime.Demography` can be wrapped in a
:class:`.DemographicModel`. Here we simulate a single population of
constant size, with the effective population size of the species, for a
megabase of generic genome.

.. code-block:: python

    model = stdgrimmsim.PiecewiseConstantSize(species.population_size)
    contig = species.get_contig(length=1_000_000)
    ts = engine.simulate(model, contig, {"pop_0": 10}, seed=12)
    print(ts.num_samples, ts.num_trees, ts.num_sites)
    # 20 45268 27207

The population of a generic model is called ``pop_0``.

.. _sec_tute_selection:
.. _sec_simulating_sel:

Incorporating selection
=======================

.. _sec_tute_genome_wide_dfe:
.. _sec_tute_selection_single_gene:

To simulate selection we add a distribution of fitness effects (DFE) to
some intervals of the contig, and use the SLiM engine. The catalog has no
DFEs of its own, so we make one: here 70% of the new mutations in the
middle of the contig are deleterious, with selection coefficients drawn
from a gamma distribution, and the rest are neutral.

.. code-block:: python

    species = stdgrimmsim.get_species("ZweBerg")
    model = species.get_demographic_model("BlackForest_1D12")
    contig = species.get_contig(length=100_000)

    dfe = stdgrimmsim.DFE(
        id="deleterious",
        description="Neutral and deleterious mutations",
        long_description="30% neutral and 70% gamma-distributed deleterious mutations.",
        mutation_types=[
            stdgrimmsim.MutationType(),
            stdgrimmsim.MutationType(distribution_type="g", distribution_args=[-0.01, 0.2]),
        ],
        proportions=[0.3, 0.7],
    )
    contig.add_dfe(intervals=[[40_000, 60_000]], DFE=dfe)

    engine = stdgrimmsim.get_engine("slim")
    ts = engine.simulate(
        model,
        contig,
        {"BlackForest": 10},
        seed=12,
        slim_scaling_factor=200,
        slim_burn_in=10,
    )

Passing ``intervals=[[0, contig.length]]`` instead would apply the DFE to
the whole contig, and any array of intervals will do, such as the
coordinates of a set of genes. SLiM records the selection coefficient of
every mutation in its metadata, so we can count the mutations that are under
selection:

.. code-block:: python

    num_selected = sum(
        any(md["selection_coeff"] != 0 for md in mut.metadata["mutation_list"])
        for mut in ts.mutations()
    )
    print(ts.num_sites, num_selected)
    # 372 53

.. _sec_tute_selective_sweep:
.. _sec_tute_moving_dfes:
.. _sec_tute_recapitation:
.. _sec_tute_missing_data:

Selective sweeps (see :func:`stdgrimmsim.selective_sweep`) and masking of
regions (the ``inclusion_mask`` and ``exclusion_mask`` arguments of
:meth:`.Species.get_contig`) work exactly as they do in stdpopsim, and are
described in the
`stdpopsim tutorial <https://popsim-consortium.github.io/stdpopsim-docs/stable/tutorial.html>`__.

.. _sec_tute_priors:

Sampling parameters from a prior
================================

To make training data for a machine-learning method it is usual to draw the
parameters of each simulation from a prior. Every species has one, centred
on the values in the catalog:

.. code-block:: python

    import numpy as np

    species = stdgrimmsim.get_species("ZweBerg")
    prior = stdgrimmsim.get_prior("ZweBerg")
    rng = np.random.default_rng(12)
    params = prior.sample(rng)
    for name, value in params.items():
        print(f"{name}: {value:.4g}")
    # generation_time: 24.95
    # population_size: 1.095e+05
    # mutation_rate: 3.123e-08
    # recombination_rate: 6.213e-08

The sampled rates go into the contig, and the sampled population size into
the model:

.. code-block:: python

    contig = species.get_contig(
        length=100_000,
        mutation_rate=params["mutation_rate"],
        recombination_rate=params["recombination_rate"],
    )
    model = stdgrimmsim.PiecewiseConstantSize(params["population_size"])
    engine = stdgrimmsim.get_engine("msprime")
    ts = engine.simulate(model, contig, {"pop_0": 5}, seed=12)
    print(ts.num_samples, ts.num_trees, ts.num_sites)
    # 10 5761 3865

``prior.sample(rng, size=1000)`` draws a thousand sets of parameters at
once, as arrays.

.. _sec_tute_analyses:

****************
Example analyses
****************

.. _sec_tute_divergence:

Divergence between the dwarves of four mountain ranges
======================================================

The mountain dwarves have a stepping-stone model with populations in four mountain ranges. We simulate two megabases for five individuals of each
population and compute the genetic divergence between every pair of
populations with tskit. The diagonal is the diversity within each
population.

.. code-block:: python

    import stdgrimmsim

    species = stdgrimmsim.get_species("ZweBerg")
    model = species.get_demographic_model("FourMountainRanges_4D12")
    contig = species.get_contig(length=2_000_000)
    names = [pop.name for pop in model.populations if pop.allow_samples]
    engine = stdgrimmsim.get_engine("msprime")
    ts = engine.simulate(model, contig, {name: 5 for name in names}, seed=12)

    n = len(names)
    sample_sets = [ts.samples(population=j) for j in range(n)]
    indexes = [(j, k) for j in range(n) for k in range(n)]
    divergence = ts.divergence(sample_sets, indexes=indexes).reshape(n, n)

    print(f"{'':12}" + "".join(f"{name:>12}" for name in names))
    for name, row in zip(names, divergence):
        print(f"{name:12}" + "".join(f"{x:12.6f}" for x in row))
    #              BlackForest        Harz  Erzgebirge        Alps
    # BlackForest     0.004539    0.005010    0.005111    0.004793
    # Harz            0.005010    0.003592    0.004408    0.005028
    # Erzgebirge      0.005111    0.004408    0.003269    0.005147
    # Alps            0.004793    0.005028    0.005147    0.003241

Populations that split longer ago, or that exchange fewer migrants, have
diverged more from each other.
