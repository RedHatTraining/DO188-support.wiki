= Instructor Guide: DO188 Red Hat OpenShift Developer I: Introduction to Containers with Podman
:doctype: book
:customer:  GLS
:listing-caption: Listing
:toc:
:toclevels: 7
:sectnums:
:sectnumlevels: 6
:numbered:
:chapter-label:
:pdf-page-size: LETTER
:icons: font
ifdef::backend-pdf[]
:title-page-background-image: image:images/Training_Cover.png[pdfwidth=8.0in,position=top left]
:pygments-style: tango
:source-highlighter: pygments
endif::[]
ifndef::env-github[:icons: font]
ifdef::env-github[]
:status:
:outfilesuffix: .adoc
:caution-caption: :fire:
:important-caption: :exclamation:
:note-caption: :paperclip:
:tip-caption: :bulb:
:warning-caption: :warning:
endif::[]
:revnumber: 1.0

:sectnums!:
== Red Hat OpenShift Container Platform 4.10

.Edition 1# 20220923

Copyright ©2022 Red Hat

.*Authors:*
* Alejandro Serna-Borja
* Enol Alvarez de Prado
* Marek Czernek
* Guy Bianco IV
* Natalie Lind
* Austin Garrigus
* Maria Ordonez

.*Editors:*
* Sam Ffrench

.*Course Architect:*
* Zachary Gutterman
* Ravishankar Srinivasan

*Contributors:* Richard Allred, Ravishankar Srinivasan, Joel Birchler, Chetan Tiwary, Heider Souza

=== Document Conventions

This section describes various conventions and practices that are used throughout all Red Hat Training courses.

=== Admonitions

Red Hat Training courses use the following admonitions:

[NOTE]
====
Notes are tips, shortcuts, or alternative approaches to the task at hand.
Ignoring a note should have no negative consequences, but you might miss out on something that makes your life easier.
====

[IMPORTANT]
====
Important sections provide details of information that is easily missed: configuration changes that apply only to the current session, or services that need restarting before an update applies.
Ignoring these admonitions will not cause data loss, but might cause irritation and frustration.
====

[WARNING]
====
Do not ignore warnings.
Ignoring these admonitions will most likely cause data loss.
====


=== Inclusive Language

Red Hat Training is currently reviewing its use of language in various areas to help remove any potentially offensive terms.
This is an ongoing process and requires alignment with the products and services that are covered in Red Hat Training courses.
Red Hat appreciates your patience during this process.

== Course Timing

The following chapter timings are estimates and they likely represent best case scenarios.
Even though there are many pages to cover each day, the daily estimates provide a buffer.
This buffer can be used in case lectures or exercises take longer than estimated or there are classroom discussions.

=== ILT

// Add a table for each day

[frame="all"]
.Day 1 (ILT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Introduction |2 minutes (12 minutes with i18n)
|Chapter 1 |50 minutes
|Chapter 2 |165 minutes
|Chapter 3 |80 minutes
|Chapter 4 |75 minutes
|Total for day |372 minutes (382 minutes with i18n)
|===

[frame="all"]
.Day 2 (ILT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Chapter 4 |95 minutes
|Chapter 5 |105 minutes
|Chapter 6 |110 minutes
|Chapter 7 |75 minutes
|Total for day |385 minutes
|===

[frame="all"]
.Day 3 (ILT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Chapter 7 |30 minutes
|Chapter 8 |205 minutes
|Chapter 9 |105 minutes
|Total for day |340 minutes
|===

=== VT

// Add a table for each day


[frame="all"]
.Day 1 (VT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Introduction |2 minutes (12 minutes with i18n)
|Chapter 1 |50 minutes
|Chapter 2 |165 minutes
|Chapter 3 |80 minutes
|Total for day |297 minutes (382 minutes with i18n)
|===

[frame="all"]
.Day 2 (VT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Chapter 4 |170 minutes
|Chapter 5 |105 minutes
|Chapter 6 |25 minutes
|Total for day |300 minutes
|===

[frame="all"]
.Day 3 (VT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Chapter 6 |85 minutes
|Chapter 7 |105 minutes
|Chapter 8 |115 minutes
|Total for day |305 minutes
|===

.Day 4 (VT)
[cols="1,1",options="header"]
|===
|Activity |Time
|Chapter 8 |90 minutes
|Chapter 9 |105 minutes
|Total for day |195 minutes
|===

== Introduction

=== Overview

Cover introductory material for this class.

=== Schedule

.ILT/VT Schedule
[cols="1,1,1,1", options="header"]
|===
|Section |Title |Presentation and Engagement Methods |Time (minutes)
|1 |Introduction content |P: Lecture |x
|2 |Orientation to the Classroom Environment |P: Lecture |x
|3 |Performing Lab Exercises |P: Lecture |x
4+|Total Time: x minutes
|===

=== Course Introduction

==== Objectives

* Welcome students and provide an orientation to the class, classroom hardware, and facility or
    VT environment.

=== Orientation to the Classroom Environment

==== Objectives

* Orient students to their classroom hardware and how to access it for upcoming lab exercises.

=== Performing Lab Exercises

* Description of lab activity types


:sectnums:
== Introduction and Overview of Containers

=== Chapter Information

Describe how containers facilitate application development.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Introduction to Containers
|P: Lecture
|20
|A: Matching Quiz
|5

.2+|2
.2+|Introduction to Kubernetes and OpenShift
|P: Lecture
|20
|A: Matching Quiz
|5


4+|Total Time: 50 minutes
|===


// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.

== Podman Basics

=== Chapter Information

Manage and run containers with Podman.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Creating Containers with Podman
|P: Lecture
|15
|A: Guided Exercise
|15

.2+|2
.2+|Container Networking Basics
|P: Lecture
|20
|A: Matching Quiz
|5

.2+|3
.2+|Accessing Containerized Network Services
|P: Lecture
|15
|A: Guided Exercise
|15

.2+|4
.2+|Accessing Containers
|P: Lecture
|15
|A: Guided Exercise
|15

.2+|5
.2+|Managing the Container Lifecycle
|P: Lecture
|15
|A: Guided Exercise
|15


.2+|6
.2+|Podman Basics
|A: Lab
|20

4+|Total Time: 165 minutes
|===


// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.


== Container Images

=== Chapter Information

Navigate container registries to find and manage container images.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Container Image Registries
|P: Lecture
|15
|A: Guided Exercise
|15

.2+|2
.2+|Managing Images
|P: Lecture
|15
|A: Guided Exercise
|15

.2+|3
.2+|Container Images
|A: Lab
|20

4+|Total Time: 80 minutes
|===


// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.

== Custom Container Images

=== Chapter Information

Build custom container images to containerize applications.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Create Images with Containerfiles
|P: Lecture
|25
|A: Guided Exercise
|25

.2+|2
.2+|Build Images with Advanced Containerfile Instructions
|P: Lecture
|25
|A: Guided Exercise
|25

.2+|3
.2+|Rootless Podman
|P: Lecture
|20
|A: Guided Exercise
|20

.2+|4
.2+|Custom Container Images
|A: Lab
|30

4+|Total Time: 170 minutes
|===


// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.

== Persisting Data

=== Chapter Information

Run database containers with persistence.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Volume Mounting
|P: Lecture
|20
|A: Guided Exercise
|20

.2+|2
.2+|Working with Databases
|P: Lecture
|20
|A: Guided Exercise
|20

.2+|3
.2+|Persisting Data
|A: Lab
|25

4+|Total Time: 105 minutes
|===

// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.

== Troubleshooting Containers

=== Chapter Information

Analyze container logs and configure a remote debugger.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Container Logging and Troubleshooting
|P: Lecture
|25
|A: Guided Exercise
|25

.2+|2
.2+|Remote Debugging Containers
|P: Lecture
|15
|A: Guided Exercise
|15

.2+|3
.2+|Troubleshooting Containers
|A: Lab
|30

4+|Total Time: 110 minutes
|===

// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.

== Multi-container Applications with Compose

=== Chapter Information

Run multi-container applications with Podman Compose.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Compose Overview and Use Cases
|P: Lecture
|20
|A: Quiz
|5

.2+|2
.2+|Build Developer Environments with Compose
|P: Lecture
|25
|A: Guided Exercise
|25

.2+|3
.2+|Multi-container Applications with Compose
|A: Lab
|30

4+|Total Time: 105 minutes
|===

// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.

== Container Orchestration with OpenShift and Kubernetes

=== Chapter Information

Orchestrate containerized applications with Kubernetes and OpenShift.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Deploy Applications in OpenShift
|P: Lecture
|35
|A: Guided Exercise
|45

.2+|2
.2+|Multi-pod Applications
|P: Lecture
|35
|A: Guided Exercise
|45

.2+|3
.2+|Container Orchestration with Kubernetes and OpenShift
|A: Lab
|45

4+|Total Time: 205 minutes
|===

// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

* The classroom environment might take a long time to start.
If you begin the day with this chapter, ensure students start their environments early.


List instructor tips and suggestions here.

== Comprehensive Review

=== Chapter Information

Review tasks from Red Hat OpenShift Developer I: Introduction to Containers with Podman.

=== Chapter Schedule

.ILT/VT Schedule
[cols="10a,30a,20a,10a", options="header"]
|===
|Section
|Title
|Presentation and Engagement Methods
|Time (minutes)

.2+|1
.2+|Comprehensive Review
|P: Lecture
|5
|A: Lab
|100

4+|Total Time: 105 minutes
|===

// Add Instructor Tips as needed
=== Instructor Tips and Suggestions

List instructor tips and suggestions here.