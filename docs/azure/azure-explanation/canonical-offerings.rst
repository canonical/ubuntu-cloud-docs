.. meta::
   :description: Learn about Canonical's Ubuntu image offerings on Azure, including Pro, minimal, CVM, and CIS-hardened images for cloud workloads. Includes details about kernel variants and collaborative optimizations done with Microsoft.

.. _canonical-offerings:

Canonical's offerings on Azure
==============================


Azure-optimized Ubuntu images
------------------------------

Ubuntu images are specifically fine-tuned to maximize performance on Azure infrastructure and support the latest cloud features as they are released. The images integrate with core Azure services, such as Azure Pricing, Azure Guest Patching Service (AzGPS), and Update Management Center.

* `Server images`_ are general-purpose images customized for Azure Virtual Machines. These images are also available with `Ubuntu Pro`_ enabled.

* :ref:`Minimal images <all-clouds:ubuntu-base-and-minimal-images>` are designed for automated deployment at scale with a reduced default package set. For example, tools such as those for interactive usage are omitted. They are much smaller, boot faster, and require fewer security updates over time due to the fewer installed packages. These images are also available with `Ubuntu Pro`_ enabled.

*  :ref:`Confidential Virtual Machine (CVM) images <azure-cvms>` provide enhanced security features designed to protect data at rest, in use, and during boot. CVM images are intended for use with Azure's confidential computing capabilities using hardware-enabled security features. These images are also available with `Ubuntu Pro`_ enabled.

* GB200-Compatible Server images are optimized for AI and designed to run on `NVIDIA GB200 hardware`_. These images are also available with `Ubuntu Pro`_ enabled.

* `Ubuntu Pro images`_ are premium images that include 10 years of Expanded Security Maintenance (ESM). The Legacy add-on extends ESM by a further five years, for up to 15 years total. These images also include the `kernel Livepatch service`_ and optional `24/7 enterprise-grade support`_. Additional Pro entitlements such as `FIPS-certified modules`_ and the `Ubuntu Security Guide`_ are also available to install.

* `Ubuntu Pro FIPS images`_ are built on Ubuntu Pro, but with the FIPS-certified modules pre-installed so that they are used from the first boot of the image. Intended for high-security or government usage.

* `Ubuntu Pro Minimal CIS images`_ are built on Ubuntu Pro and are CIS-hardened with a minimal footprint to maximize security. These images are available with CIS Level 1 or CIS Level 2 hardening.

The availability of each of these images and the means to find them on Azure is described in the :ref:`Find Ubuntu images <find-ubuntu-images>` page.

Optimizations for Azure
-----------------------

Integration with Azure systems
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ubuntu on Azure cloud integrates with the Systems Manager, ensuring that system management tools work natively for instances on the platform. This includes everything from Azure Update Manager and Security Center, to Azure Policy, to using Azure AD to manage your SSH logins. A number of Microsoft products are built on Ubuntu, such as Azure Kubernetes Service and Databricks.

Customized kernel
~~~~~~~~~~~~~~~~~

The ``linux-azure`` kernel enables accelerated networking for the InfiniBand capable instances, as well as consistent support for the Single Root I/O Virtualization (SR-IOV) on the present hardware, enabling network traffic to bypass the virtualization stack and achieve almost native performance. It comes with FPGA support out of the box, taking advantage of Project Catapult to provide performance without the cost and complexity of a custom ASIC.

Kernel variants
+++++++++++++++

In addition to the default ``linux-azure`` kernel on Azure, Canonical produces kernel variants:

- ``linux-azure-fde``: Enables support for Azure Confidential Compute and is installed in :ref:`Ubuntu CVM images <azure-cvms>`.
- ``linux-azure-nvidia``: The kernel for GB200-Compatible Server images to enable support for `NVIDIA GB200 hardware`_.
- ``linux-azure-fips``: The FIPS-compliant kernel for Ubuntu images on Azure. Installed in `Ubuntu Pro FIPS images`_.

Boot architecture support
~~~~~~~~~~~~~~~~~~~~~~~~~

Ubuntu images support modern UEFI and legacy non-UEFI boot architectures. `Generation 2 VMs on Azure`_ rely on UEFI support for `Trusted Launch` and larger boot volume features. Generation 2 VMs require an Ubuntu Gen2 image and compatible `Generation 2 VM size`_ to boot, while Generation 1 VMs need an Ubuntu Gen1 image to boot. Consult Microsoft's `Comparison of Azure VM generations`_ for more information on which generation best suits your needs.

Additional offerings on Azure
-----------------------------

1. `Managed Kubeflow on Azure`_, a Marketplace solution for common Kubeflow deployments that leverages Canonical's Charmed Kubeflow on Azure infrastructure. If you are looking for a more customized deployment, refer to our `Charmed Kubeflow`_ page to get in touch.
#. `Anbox on Azure`_, that allows users to run Android apps on Azure at scale
#. `Landscape on Azure`_, for managing your Ubuntu deployments at scale
#. Collaboration with Azure's AKS team to support the :ref:`Azure Kubernetes worker node <ubuntu-on-aks-worker-nodes>` image, as these worker nodes nearly always run Ubuntu
#. Collaboration with the Azure Guest Patching Service and Update Manager teams to ensure simple security patch management for users
#. Collaboration with the .Net team on `Chiseled .Net images`_ that have a smaller size and security cross-section

.. _`Server images`: https://ubuntu.com/azure
.. _`Ubuntu Pro`: https://ubuntu.com/azure/pro
.. _`NVIDIA GB200 hardware`: https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nd-gb200-v6-series?tabs=sizebasic
.. _`Ubuntu Pro images`: https://ubuntu.com/azure/pro
.. _`kernel Livepatch service`: https://ubuntu.com/security/livepatch
.. _`24/7 enterprise-grade support`: https://ubuntu.com/azure/support
.. _`FIPS-certified modules`: https://documentation.ubuntu.com/security/compliance/fips/fips-overview/
.. _`Ubuntu Security Guide`: https://documentation.ubuntu.com/security/compliance/usg/
.. _`Ubuntu Pro FIPS images`: https://ubuntu.com/azure/fips
.. _`Ubuntu Pro Minimal CIS images`: https://ubuntu.com/security/cis
.. _`Anbox on Azure`: https://canonical.com/anbox-cloud/docs/howto/install-appliance/install-on-azure/
.. _`Chiseled .Net images`: https://devblogs.microsoft.com/dotnet/dotnet-6-is-now-in-ubuntu-2204
.. _`Landscape on Azure`: https://ubuntu.com/landscape/docs/how-to-guides/landscape-installation-and-set-up/cloud-providers/install-on-microsoft-azure/
.. _`Generation 2 VMs on Azure`: https://learn.microsoft.com/en-us/azure/virtual-machines/generation-2
.. _`Generation 2 VM size`: https://learn.microsoft.com/en-us/azure/virtual-machines/generation-2#generation-2-vm-sizes
.. _`Comparison of Azure VM generations`: https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/should-i-create-a-generation-1-or-2-virtual-machine-in-hyper-v
.. _`Managed Kubeflow on Azure`: https://marketplace.microsoft.com/en-us/product/canonical.managed-kubeflow
.. _`Charmed Kubeflow`: https://canonical.com/mlops/kubeflow
