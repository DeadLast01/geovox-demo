GEOVOX SCENE BUNDLE

  project   forge
  built     2026-12-16T09:03:45Z
  revision  76beaa2

This folder is self contained. It needs no installation, no account and no
network connection. Everything the scene draws is in here.


HOW TO OPEN IT
==============

There are two ways. The first is better if you have it available.


1. PUT THE FOLDER ON A SHARE OR A WEB SERVER

   Copy the whole folder to an intranet share, a SharePoint document library,
   or any static web host your organisation already uses. Then browse to
   index.html in it.

   This is the way to do it if more than one person needs to look at the
   scene, and it is the way it will be used in a data room. Nothing needs to
   be installed at the viewer's end.

   The folder can sit at any depth inside a site. It finds its own files from
   wherever it is placed.


2. OPEN IT FROM THIS FOLDER, ON ONE MACHINE

   macOS:    double click  open_scene.command
   Windows:  double click  open_scene.bat

   A small window appears and your browser opens the scene. Leave that window
   open while you are using the scene, and close it when you are finished.

   This starts a tiny web server that is visible only to this computer.
   Nothing is installed and nothing leaves the machine.

   It needs Python 3, which macOS has and many Windows machines do not. If it
   says Python was not found, use method 1, or ask whoever gave you this
   bundle to host it for you.


WHY NOT JUST DOUBLE CLICK index.html
====================================

You will get a black page. Browsers refuse to let a page opened directly from
a folder load the data files beside it. That is a security rule in the
browser, not a fault in this bundle, and it applies to every browser. The
scene has to be served, which is what both methods above do.


CHECKING THIS COPY IS INTACT
============================

CHECKSUMS.txt lists a SHA-256 for every file. To verify:

  macOS or Linux:   shasum -a 256 -c CHECKSUMS.txt
  Windows:          certutil -hashfile <filename> SHA256   (one file at a time)

bundle.json carries the same identity as the header above, in a form a
computer can read without opening the scene.


WHAT IS IN HERE
===============

  index.html      the scene
  assets/         the viewer program
  scene.json      which layers this scene loads
  load.json       each file the scene loads at the start, with its size
  projects/       the scene's own data, its provenance and its pages
  projects/forge/brand/UtahFORGE-logo-updated2025-7015x1717-1.png
                  the data source's own logo, as it publishes it
  bundle.json     project, build time and revision
  CHECKSUMS.txt   a SHA-256 for every file
  serve.py        the small server used by the two launchers
  README.txt      this file


DATA ATTRIBUTION
================

Some of the data in this scene is published under a licence that asks for the
source to be credited wherever the data is shown or passed on. Each credit is
given here as the scene's own cards give it:

  - This product includes color specifications and designs developed by
    Cynthia Brewer (http://colorbrewer.org/).

  - Data: Utah FORGE, 2018-19 Reflection Processing, GDR submission 1141, DOI
    10.15121/1542059, licensed CC BY 4.0. Processed by Land Seismic Noise
    Specialists for Utah FORGE.
