.. meta::
   :description: Learn about the specific Ubuntu images available on OKE worker nodes for different OKE versions. 

.. _ubuntu-availability-on-oke:

Ubuntu availability on OKE
==========================

This page provides information about accessing Ubuntu OKE images, including the access requirements, available Ubuntu releases, supported Kubernetes versions, and networking plugin availability.

.. include:: ../../reuse/OKE-nodes.txt
   :start-after: Start: Get Ubuntu image access
   :end-before: End: Get Ubuntu image access


Available releases
------------------

The following Ubuntu images are available for worker nodes on Oracle Kubernetes Engine (OKE) in Oracle Cloud.

**Ubuntu images are available for both AMD64 and ARM64 architectures.**

.. list-table::
   :header-rows: 1

   * - Ubuntu Release
     - OKE Version
     - End of Life
   * - 22.04 (Jammy Jellyfish)
     - 1.34.1
     - 30 days after 1.37.1 OKE Release
   * -
     - 1.35.2
     - 30 days after 1.38.1 OKE Release

   * - 24.04 (Noble Numbat)
     - 1.34.1
     - 30 days after 1.37.1 OKE Release
   * -
     - 1.35.2
     - 30 days after 1.38.1 OKE Release
   * -
     - 1.36.1
     - 30 days after 1.39.1 OKE Release

   * - 26.04 (Resolute Raccoon)
     - 1.35.2
     - 30 days after 1.38.1 OKE Release
   * -
     - 1.36.1
     - 30 days after 1.39.1 OKE Release


Networking plugin availability
------------------------------

The availability of networking plugins (Flannel / VCN Native) depends on the type of OKE node being used:

.. list-table::
   :header-rows: 1

   * - Node Type
     - Plugin
     - Supported
   * - Managed
     - Flannel
     - Yes
   * -
     - VCN Native
     - Yes
   * - Self-Managed
     - Flannel
     - Yes
   * -
     - VCN Native
     - Yes

Related how-to guides
---------------------

For step-by-step instructions on deploying Ubuntu nodes on OKE, see:

- :ref:`Deploy Ubuntu OKE nodes using Oracle Cloud Console <deploy-ubuntu-oke-nodes-using-console>`
- :ref:`Deploy Ubuntu OKE nodes using CLI <deploy-ubuntu-oke-nodes-using-cli>`
- :ref:`Deploy Ubuntu OKE nodes using Terraform <deploy-ubuntu-oke-nodes-using-terraform>`

.. _`Policy`: https://cloud.oracle.com/identity/domains/policies
