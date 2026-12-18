.. _sec_catalog:

=======
Catalog
=======

This catalog lists every species from German folklore and mythology available
for simulation in ``stdgrimmsim`` — 32 species and 150 demographic models.
Each has made-up but population-genetically plausible genomes and demographic
histories tied to geographic regions (Black Forest, Harz, Rhine, Bavaria,
Prussia, Saxony, etc.) and to Grimm fairy tales where relevant.

For a compact list of all 150 models with links into this page, see
:doc:`All demographic models <all_models>` (also in the sidebar).

A diagram of each model is shown where one has been drawn. They are made by
``python docs/generate_demography_figures.py``, which needs ``demesdraw``.

Example: simulate mountain dwarf samples under the Black Forest demographic model:

.. code-block:: console

    $ stdgrimmsim ZweBerg -d BlackForest_1D12 -L 100000 -o dwarves.trees BlackForest:10


.. _fairy-tale-grimm:

Fairy tale & Grimm
==================

.. _mountain-dwarves:

**Mountain Dwarves** (*Zwergus bergensis*) — Bergzwerge from Grimm and regional
folklore, associated with mines and forests (e.g. Snow White's dwarves, Harz and Schwarzwald).

.. speciescatalog:: ZweBerg

**Frau Holle** (*Holle hesseensis*) — The fairy-tale figure from Grimm KHM 24,
associated with the well, snow, and the realm beyond (Hesse/Thuringia).

.. speciescatalog:: FraHol

**Heinzelmaennchen** (*Heinzelmaennchen coloniensis*) — The helpful elves of Cologne
who secretly did the townspeople's work at night, until a tailor's wife spied on them (Kopisch 1836).

.. speciescatalog:: HeiCol

**Kobold** (*Koboldus domesticus*) — House spirits bound to hearth and home,
ranging from helpful household helpers to mischievous mine spirits (Berggeist).

.. speciescatalog:: KobHau

**Rumpelstiltskin** (*Rumpelstilzchen thuringiensis*) — The gold-spinning imp of Grimm KHM 55.

.. speciescatalog:: RumSti

**Seven Ravens** (*Corvus septem ravens*) — The brothers turned into ravens in Grimm KHM 25 (*Die sieben Raben*).

.. speciescatalog:: SieRab

**Cinderella doves** (*Aschenputtel doves*) — The doves of the hazel tree in Grimm KHM 21 (*Aschenputtel*).

.. speciescatalog:: AscPut

**Town Musicians of Bremen** (*Bremer stadtmusikanten*) — The donkey, dog, cat and rooster of Grimm KHM 27.

.. speciescatalog:: BreSta


.. _water-river-spirits:

Water & river spirits
=====================

**Nix** (*Nixus rhenanus*) — Water spirits from Rhine and Elbe folklore (Nix, Nixe).

.. speciescatalog:: NixRhe

**Loreley** (*Loreley rhenanus*) — The spirit of the Loreley rock on the Rhine (Brentano, Heine).

.. speciescatalog:: LorRhe

**Flussfee** (*Flussfee aquaticus*) — River fairies of the Rhine tributaries
(Main, Moselle, Neckar), linked to regional German river folklore.

.. speciescatalog:: FeeFlu


.. _forest-spirits:

Forest & nocturnal spirits
==========================

**Erlkoenig** (*Erlkoenig sylvestris*) — The Alder King of Goethe's ballad
and Herder's Danish Ellerkonge translation, haunting forest paths at dusk.

.. speciescatalog:: ErlKoe

**Alp** (*Alpus nocturnalis*) — The nightmare spirit (Alpdruck) that sits
on sleepers' chests, widespread in German and Alpine folklore.

.. speciescatalog:: AlpNac

**Wilde Jagd** (*Wildjaeger germanicus*) — The Wild Hunt, a spectral
host of riders that sweeps across the night sky (Grimm, *Deutsche Mythologie*).

.. speciescatalog:: WilJae

**Mill Ghost** (*Muellerin geisterhaft*) — The Mühlengeist that haunts the mills of the Black Forest.

.. speciescatalog:: MueGei


.. _mountain-regional-mythology:

Mountain & regional mythology
=============================

**Rübezahl** (*Ruebezahl harzensis*) — Mountain spirit (Berggeist) of the Riesengebirge (Krkonoše) and Harz.

.. speciescatalog:: RueHar

**Black Forest spirit** (*Silvani schwarzwaldensis*) — Forest spirits of the Schwarzwald.

.. speciescatalog:: SchWar

**Erzgebirge spirit** (*Bergmann erzgebirgensis*) — The Bergmännlein of the Ore Mountain mines.

.. speciescatalog:: SaxErz


.. _regional-spirits:

Regional spirits
================

**Wolpertinger** (*Wolpertingerus bavarius*) — The hybrid creature of the Bavarian forests.

.. speciescatalog:: WolBay

**Berchta** (*Berchta alpina*) — Berchta or Perchta, the winter figure of Bavaria and the Alps.

.. speciescatalog:: BerAlp

**Moosweib** (*Moosweib bavaricum*) — The moss woman of the Bavarian Forest.

.. speciescatalog:: MooBay

**Puk** (*Puk prussicus*) — The Prussian house spirit.

.. speciescatalog:: PukPru

**East Prussian Baltic spirit** (*Ostpreussius balticus*) — A spirit of the Curonian Spit and the Memelland.

.. speciescatalog:: OstBal

**Masurian lake spirit** (*Masurius lacustris*) — A spirit of the Masurian lakes.

.. speciescatalog:: MasLak

**Pomeranian Baltic spirit** (*Pommersch balticus*) — A spirit of the Pomeranian coast.

.. speciescatalog:: PomBal


.. _shape-shifters-beasts:

Shape-shifters & mythical beasts
================================

**Werwolf** (*Werwolfus lupinus*) — Werewolves from German trial records
and folklore, particularly the Rhineland, Bavaria, and Livonian traditions.

.. speciescatalog:: WerWol

**Lindwurm** (*Lindwurm draconicus*) — The wingless dragon of Germanic
legend (Nibelungenlied's Fafnir, Klagenfurt Lindwurm), with long generation
times and small populations driven near extinction by hero-slaying.

.. speciescatalog:: LinDra

**Firedrake** (*Draco feuerspeiensis*) — The fire-breathing dragon of medieval legend.

.. speciescatalog:: DraFeu

**Basilisk** (*Basiliscus rex*) — The serpent king whose gaze turns to stone.

.. speciescatalog:: BasRex


.. _germanic-mythology:

Germanic mythology and later
============================

**Frost Giant** (*Jotunnus riesensis*) — The Jotun of Germanic mythology.

.. speciescatalog:: JotRie

**Valkyrie** (*Valkyria kriegensis*) — The choosers of the slain.

.. speciescatalog:: ValKri

**Walpurgis Witch** (*Hexara walpurgis*) — The witches who gather on the Brocken on Walpurgis Night.

.. speciescatalog:: HexWal


.. _generic-models:

Generic models
==============

In addition to the species-specific models listed in this catalog, ``stdgrimmsim`` offers
generic demographic models that can be run with any species.
These are described in the :ref:`API <sec_api_generic_models>`.

 - :meth:`stdgrimmsim.PiecewiseConstantSize`
 - :meth:`stdgrimmsim.IsolationWithMigration`
